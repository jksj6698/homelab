# Homelab — architecture et sécurité

Un homelab devenu une petite plateforme d'hébergement : il fait tourner des sites web en production, avec une
posture de sécurité et d'exploitation inspirée des infrastructures d'entreprise, sur quelques mini-PC et
Raspberry Pi.

Ce dépôt décrit **l'architecture retenue et ses mécanismes** ; elle se construit étape par étape. Il ne contient
volontairement ni adresse, ni nom de machine ou de domaine, ni version, ni horaire, ni état détaillé : de quoi
comprendre l'approche, rien qui aiderait à attaquer.

Les schémas sont écrits en [Mermaid](https://mermaid.js.org/) : GitHub les affiche directement.

## L'idée

Le petit matériel ne gagne pas en puissance brute. Il gagne par la conception :

- **Rien ne part en production sans une clé matérielle.** Chaque changement est relu puis signé sur un poste dédié ;
  les machines refusent tout ce qui n'est pas signé.
- **Celui qui applique vérifie.** Chaque machine tire elle-même sa configuration signée ; aucun automate n'a les droits
  partout.
- **Le code non fiable vit à part.** Ce qui vient d'internet ou d'un aperçu tourne dans une zone qui ne joint jamais le
  cœur.
- **Une façon de déployer par couche** : GitOps dans le cluster, tirage signé sur les VM, infra as code pour créer les
  VM, la main et une fiche pour le niveau 0.
- **L'IA conseille, elle ne décide pas.** Un modèle local explique les alertes ; il ne peut ni agir sur l'infra ni faire
  taire une alerte.
- **Prouver plutôt qu'affirmer.** Chaque promesse a son exercice : coupure de courant, restauration, reprise complète.

## En bref

- **Un cluster Kubernetes immuable** (Talos) sur trois Raspberry Pi, pour l'entrée et les sites : aucun shell, aucun
  SSH, chaque nœud se réinstalle depuis git.
- **Aucun port ouvert à la maison** : un petit VPS relaie le trafic sans le déchiffrer, par un tunnel ouvert de
  l'intérieur ; un second VPS surveille de l'extérieur et garde une copie statique des sites.
- **Des étages par niveau de confiance** : portail client, cœur (dépôt de production, coffre de mots de passe,
  certificats, runner de confiance), exploitation, usine de construction, zone non fiable, coffre des sauvegardes.
- **Une chaîne de changement signée de bout en bout** : relecture complète, signature par clé matérielle, construction
  sans réseau, deux signatures exigées à l'admission.
- **Administration par Teleport**, seule porte d'entrée, depuis un seul poste, avec clé matérielle à chaque session.
- **Secrets chiffrés dans git** (SOPS et age) ; aucun secret en clair sur un poste ou dans un dépôt.
- **Détection en couches** : Wazuh, Falco, Suricata, CrowdSec, audit de Kubernetes, jetons pièges, surveillance
  externe.
- **Sauvegardes 3-2-1** : coffre sans droit d'effacement, copie hors site tirée, copie hors ligne, restaurations
  essayées.

## Sommaire

| Page | Contenu |
|---|---|
| [Architecture](docs/01-architecture.md) | Les étages, ce qui tourne où, et les principes qui les tiennent |
| [Réseau](docs/02-reseau.md) | Entrée par VPS, zones, matrice des flux, sortie filtrée |
| [Accès d'administration](docs/03-acces.md) | Teleport, poste unique, niveau 0, voie de secours |
| [Sécurité](docs/04-securite.md) | Isolation, admission, défense en profondeur, secrets, leurres |
| [Approvisionnement](docs/05-approvisionnement.md) | Registre, cache de paquets, miroir git, sortie en liste blanche |
| [Chaîne de changement](docs/06-ci-cd.md) | Écrire, relire et signer, construire, autoriser, appliquer, admettre |
| [Sauvegardes](docs/07-sauvegardes.md) | Le coffre, le hors-site tiré, la copie hors ligne, ce qui est sauvé à part |
| [Certificats](docs/08-certificats.md) | Certificats publics sans identifiants dans le cluster, relais de signature |
| [Mises à jour](docs/09-mises-a-jour.md) | Tirage signé, anneaux, anti-retour, dérive, budget d'entretien |
| [Supervision](docs/10-supervision.md) | Alertes graduées, actions sûres, surveillance externe |
| [Espace client](docs/11-espace-client.md) | Portail isolé, passkeys, publication du contenu sans accès au code |
| [IA d'exploitation](docs/12-ia-exploitation.md) | Colibri : explique les alertes, sans aucun pouvoir d'agir |
| [Résilience et preuves](docs/13-resilience.md) | Pannes couvertes, relève, exercices, portes de validation |

## Briques

| Domaine | Outils |
|---|---|
| Cluster | Talos Linux, Kubernetes, Cilium (proxy L7), Flux, Kyverno, Falco |
| Virtualisation | Proxmox VE, Proxmox Backup Server, ZFS |
| Réseau et périmètre | OPNsense, Suricata, CrowdSec, Unbound, WireGuard, HAProxy |
| Web | Traefik, Caddy avec Coraza et OWASP CRS |
| Accès et identité | Teleport (édition Community, tbot), Authentik (OpenID, passkeys), Vaultwarden |
| Infra as code | OpenTofu, Ansible, étiquettes git signées, SOPS et age |
| Chaîne d'approvisionnement | Gitea, BuildKit sans root, ko, Syft, Grype, gitleaks, Opengrep, OSV-Scanner, cosign, zot, Renovate |
| Conteneurs hors cluster | Podman sans root (Quadlet) |
| Observabilité | Prometheus, Alertmanager, Grafana, Wazuh, ntfy |
| IA d'exploitation | llama.cpp, modèle local sur GPU grand public |

## Légende des schémas

```mermaid
flowchart LR
    I(("Internet"))
    F{{"Pare-feu, routeur, VPN"}}
    H[["Hyperviseur, nœud ou stockage"]]
    V["Machine virtuelle, conteneur ou service"]
    P(["Personne"])
    I --- F --- H --- V --- P
```

- Flèche pleine : flux autorisé, dans le sens où la connexion s'ouvre.
- Flèche épaisse : chemin du code ou des données.
- Flèche pointillée : flux conditionnel ou occasionnel.

## Méthode

- **Diagnostiquer avant de corriger** : la cause est prouvée (trace système, journal, comparaison d'empreintes) avant
  tout correctif.
- **Tester pour de vrai** : coupure de courant franche pendant des écritures, restauration complète, panne simulée.
  Plusieurs pièges n'étaient visibles qu'ainsi.
- **Évaluer avant de construire** : chaque plan est jugé sous trois angles (sécurité offensive, exploitation au
  quotidien, justesse technique) sur une grille de notation commune. Un défaut trouvé sur le papier coûte une heure ; en
  production, des jours.
- **Une brique n'entre que si elle est déclarée, surveillée, sauvegardée et comptée** dans un budget d'entretien
  mesuré chaque mois.
- **Tout est documenté au fil de l'eau**, décisions et pièges compris, avec une fiche pour chaque panne.
