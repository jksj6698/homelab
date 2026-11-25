# CI/CD

[← Sommaire](../README.md)

**Une image n'arrive en production que si elle a été construite par la CI, scannée, signée, puis vérifiée au moment du
déploiement.** Une image signée à la main ou venue d'ailleurs est refusée.

Les sites sont construits par **Gitea Actions**. Un seul workflow, défini au niveau de l'organisation, s'applique à tous
ses dépôts, actuels et futurs : aucun projet n'a de fichier de pipeline à maintenir.

## La chaîne

```mermaid
flowchart LR
    C["Commit signé"]
    subgraph RUN["Runner éphémère · pool élastique"]
        direction TB
        CHK["Contrôles<br/>secrets, code, dépendances"]
        BLD["Construction<br/>BuildKit sans root"]
        SCAN["Scan de l'image<br/>et SBOM"]
        SIGN["Signature<br/>clé gardée par le coffre à secrets"]
        CHK --> BLD --> SCAN --> SIGN
    end
    REG["Registre<br/>image, signature, SBOM"]
    DAST["Scan dynamique<br/>de l'aperçu"]
    DEP{"Signature<br/>et architecture<br/>valides ?"}
    OK["Déployée"]
    KO["Refus et alerte,<br/>rien ne change"]

    C ==> CHK
    SIGN ==> REG
    REG --> DAST
    REG ==> DEP
    DEP -- "oui" --> OK
    DEP -- "non" --> KO
```

| Étape | Outils | Ce qui fait échouer |
|---|---|---|
| Forge | Gitea | un commit non signé sur une branche protégée |
| Contrôles | gitleaks, semgrep, gosec, govulncheck | un secret, ou un résultat critique |
| Construction | BuildKit sans root | une erreur de build |
| Scan et SBOM | Trivy (vulnérabilités, infra as code, liste des composants en CycloneDX) | une vulnérabilité critique |
| Signature | cosign, clé dans le moteur Transit d'OpenBao | — |
| Registre | zot, scan des CVE intégré | — |
| Déploiement | cosign verify, contrôle de l'architecture | une signature absente ou invalide, une mauvaise architecture |
| Aperçu | OWASP ZAP | un résultat bloquant avant la promotion en production |

## Les runners

- **Un runner neuf par job, détruit après**, sur le pool élastique qui se réveille quand la file de jobs s'allonge (voir
  [résilience](13-resilience.md#le-pool-élastique)). Les builds ne saturent plus le disque d'une machine permanente.
- **BuildKit sans root**, avec sa propre politique de ménage du cache, plafonnée.
- **Conteneurs de job bridés** : pas de mode privilégié, aucun dossier de l'hôte monté, mémoire, processeurs et nombre
  de processus limités, durée maximale.
- **Deux architectures** : amd64 pour la façade, arm64 pour ce qui tourne sur les Raspberry Pi. Le déploiement vérifie
  l'architecture de l'image avant de la lancer.
- **Jamais à côté des joyaux** : le pool élastique exécute du code non fiable, il est de confiance basse et revient à un
  instantané propre à chaque démarrage.

## Trois branches, trois destinations

```mermaid
flowchart TB
    AUT(["Développeurs"])
    subgraph G["Forge Git"]
        D["branche dev"]
        P["branche preview"]
        M["branche main"]
    end
    PE["Aperçu interne"]
    PK["Aperçu client<br/>adresse aléatoire et mot de passe"]
    W["Production"]

    AUT -- "push" --> D
    D -- "demande d'ajout,<br/>fusionnée par le propriétaire" --> P
    P -- "demande d'ajout,<br/>fusionnée par le propriétaire" --> M
    D == "construit et déployé" ==> PE
    P == "construit, scanné, déployé" ==> PK
    M -. "automatique pour<br/>les projets autorisés" .-> W
```

- **`dev`** : chaque push part en aperçu interne.
- **`preview`** : aperçu pour le client, à une adresse aléatoire protégée par mot de passe, et scan dynamique avant toute
  promotion. Il expire après quelques jours sans nouveau déploiement.
- **`main`** : production. Le déploiement automatique est réservé aux projets explicitement autorisés.

## La mise en production

```mermaid
flowchart TB
    F(["Fusion sur main"])
    L{"Projet autorisé ?"}
    X["Rien ne se passe"]
    B["Construction, scans,<br/>signature"]
    I["Image publiée sous<br/>l'identifiant du commit"]
    S{"Signature valide<br/>et site déclaré ?"}
    R["Refus, rien n'est touché"]
    D["La façade tire cette<br/>version exacte"]
    H{"Stable, puis<br/>réponse HTTP ?"}
    OK["En ligne"]
    KO["Version précédente remise,<br/>alerte"]

    F --> L
    L -- "non" --> X
    L -- "oui" --> B --> I --> S
    S -- "non" --> R
    S -- "oui" --> D --> H
    H -- "oui" --> OK
    H -- "non" --> KO
```

- **Version exacte** : la production tire l'image du commit fusionné, jamais une étiquette « dernière version » qui
  aurait pu changer entre-temps.
- **Tirée, pas poussée** : la façade va chercher l'image au registre et vérifie elle-même la signature. Personne ne
  détient d'accès en écriture sur elle.
- **Périmètre fermé** : un site qui n'est pas déclaré dans le dépôt infra ne peut pas être touché par la CI.
- **Contrôles avant et après** : le nouveau site doit rester stable puis répondre en HTTP ; sinon, la version
  précédente revient seule.
- **Exposition** : chaque site reçoit ses propres réglages au reverse proxy, dont HSTS et une limite de débit par
  adresse, et passe par le pare-feu applicatif.

## Garde-fous

- **Commits signés obligatoires** sur `main` et sur les branches d'anneau, fusion par revue.
- **Le code du dépôt n'est jamais exécuté dans le conteneur du job** : il est seulement construit par BuildKit, ou
  envoyé tel quel. Aucune donnée du commit n'est insérée dans un script.
- **Un secret par étape**, et aucun n'apparaît dans les journaux.
- **La clé de signature ne sort jamais du coffre à secrets** : le runner demande une signature, il ne voit jamais la
  clé.
- **Branches protégées** : poussée et fusion vers `preview` et `main` réservées au propriétaire, poussée forcée
  interdite. Les règles sont posées automatiquement sur chaque nouveau dépôt.
- **Second verrou dans le workflow** : un déploiement de `preview` ou `main` est refusé si celui qui l'a déclenché n'est
  pas le propriétaire, même si une protection manquait.
- **Un seul conteneur par projet** : aucun fichier compose venu du dépôt n'est appliqué, puisqu'il pourrait demander le
  mode privilégié ou monter le disque de l'hôte.

## Deux modes de construction

| Mode | Détecté quand | Résultat |
|---|---|---|
| `dockerfile` | le dépôt contient un Dockerfile | image construite à partir de ce Dockerfile |
| `static` | pas de Dockerfile, mais un `index.html` ou plusieurs maquettes | image nginx durcie générée par le workflow, avec une page de choix quand il y a plusieurs maquettes |

## Arrêter un aperçu

- **Bouton dans la forge** (workflow manuel réservé au propriétaire) : aperçu interne, client ou les deux ; arrêt
  simple ou suppression complète.
- **Expiration automatique** des aperçus clients restés sans nouveau déploiement.
