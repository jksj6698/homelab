# Chaîne de changement

[← Sommaire](../README.md)

**Rien n'arrive en production sans être passé par une relecture complète, une clé matérielle, une construction
fermée et deux signatures.** Chaque maillon vérifie le précédent, et aucun n'a les droits partout.

## La chaîne

```mermaid
flowchart LR
    W["1. Écrire<br/>forge de dev, aperçus"]
    S["2. Relire et signer<br/>poste de signature,<br/>clé matérielle"]
    P["3. Dépôt de production<br/>refuse ce qui n'est<br/>pas signé"]
    B["4. Construire<br/>usine, sans réseau,<br/>sans clé"]
    B2["5. Seconde construction<br/>même condensat ?"]
    A["6. Autoriser<br/>runner de confiance"]
    AP["7. Appliquer<br/>VM et cluster tirent<br/>leur état"]
    AD["8. Admettre<br/>deux signatures"]

    W ==> S ==> P ==> B ==> A ==> AP ==> AD
    B --> B2 --> A
```

### 1. Écrire

Le code s'écrit sur le poste de développement et part vers une **forge de développement** (Gitea), dans la zone non
fiable. Chaque poussée construit un **aperçu** par un runner sans root, avec une analyse dynamique (OWASP ZAP). La forge
de développement ne signe jamais rien pour la production.

### 2. Relire et signer

Sur le **poste de signature**, l'administrateur récupère les changements et relit **le diff complet depuis la
dernière version signée**, jamais un résumé.

- **Les chemins sensibles attendent un jour** : configuration des outils, dépendances, scripts de construction, listes
  blanches, clés.
- **Un filtre signale les caractères invisibles ou bidirectionnels** et un résumé déterministe accompagne le diff.
- **La signature se fait par clé matérielle FIDO2**, touche physique exigée, sur le commit et sur une étiquette de
  version au numéro toujours croissant, avec une date d'expiration.

### 3. Le dépôt de production

Un dépôt git nu, dans le cœur, joint en SSH. Il n'accepte que la clé du poste de signature, et **un crochet refuse
les suppressions, les retours arrière et les objets non signés**. Il pousse ensuite vers le miroir du registre, que les
machines lisent.

### 4. Construire

L'**usine** part de l'étiquette vérifiée, jamais d'un workflow de forge. La recette est figée dans l'usine et le
conteneur de construction n'a aucune clé.

| Étape | Outils | Ce qui fait échouer |
|---|---|---|
| Secrets | gitleaks (aussi avant chaque commit) | un secret |
| Code | Opengrep, gosec, staticcheck, règles de sécurité ESLint | un résultat critique |
| Dépendances | govulncheck, OSV-Scanner (base hors ligne) | une vulnérabilité connue |
| Configuration | kubeconform, tests Kyverno, tflint, ansible-lint | une configuration invalide |
| Construction | ko pour le Go ; BuildKit sans root pour les sites, image finale `FROM scratch` sur base durcie | une erreur, ou un accès réseau |
| Preuves | SBOM (Syft) et provenance de construction, attestés | — |
| Analyse de l'image | Grype | une vulnérabilité bloquante |
| Signature « construite » | cosign, hors du conteneur | — |

- **Construction sans réseau** : les dépendances sont tirées avant, par le proxy de sortie.
- **Deux architectures** (arm64 et amd64), dans des index multi-architecture signés.
- **Reconstruction régulière de tout** par un commit de mise à jour signé (Renovate), pour suivre les correctifs.
- **Les sites ne contiennent aucun script hors liste** : une image qui en contient est refusée.

### 5. Seconde construction

Une VM jetable, sans secret, reconstruit les binaires Go de son côté. **Les condensats doivent être identiques** :
une usine compromise ne peut pas glisser seule un binaire différent.

### 6. Autoriser

Le **runner de confiance** vérifie l'étiquette, la filiation des commits, l'égalité des condensats, le SBOM, la
provenance et les analyses, puis signe « autorisée ». Les images tierces ont un condensat fixé par un commit signé et
leur signature d'origine est vérifiée avant les deux signatures maison.

### 7. Appliquer

Personne ne pousse sur les machines : **chacune tire son état et le vérifie** (voir [mises à jour](09-mises-a-jour.md)).

- **VM** : un petit outil maison tire l'étiquette du miroir, vérifie sa signature, son numéro et la filiation, puis
  applique Ansible en local et envoie un rapport signé.
- **Cluster** : Flux suit les étiquettes signées par les seules clés de l'administrateur.
- **Création des VM** : OpenTofu, dans le runner de confiance, avec un jeton limité à un pool de VM.

### 8. Admettre

- **Dans le cluster**, Kyverno exige les deux signatures, d'une clé chacune, et refuse tout le reste.
- **Sur les VM**, Podman n'accepte que les images qui portent les mêmes deux signatures.

Des tests négatifs vérifient régulièrement qu'une image signée une seule fois, ou pas du tout, est bien refusée.

### Contrôler

Le second VPS compare la version appliquée par chaque hôte et par le cluster à la dernière étiquette signée. **Un
écart qui dure sonne** : un gel oublié, un rejeu ou un retour en arrière.

## Les aperçus

| Aperçu | Pour qui | Accès |
|---|---|---|
| Interne | l'équipe | réseau de la maison et VPN |
| Client | le client | adresse aléatoire et mot de passe, expire sans nouveau déploiement |

Les aperçus vivent dans la zone non fiable, dans une VM Talos à part, chaque pod dans un bac à sable gVisor. Ils ne
reçoivent aucune signature de production.

## Le contenu des clients

Les clients modifient le contenu de leur site depuis l'espace client, sans jamais toucher au code : textes en Markdown
et images seulement, dans le seul dossier de leur site, avec une clé propre à chaque site. L'usine et le runner
n'acceptent cette clé que pour ce dossier (voir [espace client](11-espace-client.md)).
