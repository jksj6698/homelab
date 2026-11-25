# Homelab — architecture et sécurité

Un homelab devenu une petite plateforme d'hébergement : il fait tourner des sites web en production, avec une
posture de sécurité et d'exploitation inspirée des infrastructures d'entreprise, sur quelques mini-PC et
Raspberry Pi.

Ce dépôt décrit **l'architecture et les mécanismes**. Il ne contient volontairement ni adresse, ni nom de machine ou de
domaine, ni version, ni horaire, ni état détaillé : de quoi comprendre l'approche, rien qui aiderait à attaquer.

Les schémas sont écrits en [Mermaid](https://mermaid.js.org/) : GitHub les affiche directement.

## L'idée

Le petit matériel ne gagne pas en puissance brute. Il gagne par la conception :

- **L'isolation suit l'exposition.** Plus un composant est exposé, plus sa frontière est dure : micro-VM pour les sites
  clients, une VM par service sensible, des conteneurs dans des VM pour l'interne. Aucun conteneur ne partage le noyau
  d'un hyperviseur.
- **Aucun hôte ne fait confiance à un autre.** Chaque niveau de confiance a sa machine physique, sans cluster ni clé
  partagée entre eux.
- **Tout l'état est dans git, signé.** Une machine n'applique que des commits et des images signés ; la reconstruire,
  c'est réappliquer.
- **Rien de manuel en production.** Une correction à la main est une dérive : elle est détectée et signalée.
- **L'IA conseille, elle ne décide pas.** Un modèle local trie les alertes ; il ne peut ni agir sur l'infra ni faire
  taire une alerte critique.
- **Dormir par défaut.** La puissance de calcul en plus ne s'allume que quand elle sert.
- **Prouver plutôt qu'affirmer.** Chaque promesse a sa mesure : restauration, reconstruction, bascule, consommation.

## En bref

- **Quatre étages physiques** derrière un pare-feu central : la façade exposée, le cœur (identité, secrets, forge,
  bases), la plateforme (observation et outils internes) et le coffre des sauvegardes.
- **Aucun port ouvert à la maison** : le public arrive par deux petits VPS qui ne déchiffrent rien et relaient le
  trafic par des tunnels ouverts de l'intérieur.
- **Sites clients en micro-VM Kata**, chacune avec son propre noyau, derrière un reverse proxy avec WAF.
- **Administration par Teleport** en haute disponibilité, seule porte d'entrée, avec certificats courts et sessions
  enregistrées.
- **Identité des clients** : un fournisseur unique (OpenID), clés d'accès (passkeys), session liée au réseau du client.
- **Secrets dans OpenBao** : identifiants de base de données dynamiques, certificats internes de quelques jours.
- **Chaîne d'approvisionnement signée** : build éphémère, scans, SBOM, signature cosign, vérification au déploiement.
- **GitOps et anneaux** : les machines tirent leur état d'étiquettes git signées, avec portes de santé et retour arrière.
- **Observabilité en cinq couches**, supervision externe hors de la maison, et une IA d'exploitation locale.
- **Sauvegardes 3-2-1** : coffre sans droit d'effacement, copie hors site tirée, copie hors ligne, restauration testée
  chaque semaine.

## Sommaire

| Page | Contenu |
|---|---|
| [Architecture](docs/01-architecture.md) | Les étages, ce qui tourne où, et les principes qui les tiennent |
| [Réseau](docs/02-reseau.md) | Entrée par VPS, zones, matrice des flux, sortie filtrée |
| [Accès d'administration](docs/03-acces.md) | Teleport en haute disponibilité, accès à distance, voie de secours |
| [Sécurité](docs/04-securite.md) | Isolation, défense en profondeur, identité, secrets, leurres |
| [Approvisionnement](docs/05-approvisionnement.md) | Registre et cache de paquets, sortie internet en liste blanche |
| [CI/CD](docs/06-ci-cd.md) | Builds éphémères, images scannées et signées, trois branches, trois destinations |
| [Sauvegardes](docs/07-sauvegardes.md) | Le coffre, les bases à la minute, le hors-site tiré et la copie hors ligne |
| [Certificats](docs/08-certificats.md) | Certificats publics et PKI interne de courte durée |
| [Mises à jour](docs/09-mises-a-jour.md) | GitOps, anneaux par étiquettes signées, dérive, retour arrière |
| [Supervision](docs/10-supervision.md) | Cinq couches d'observation, alertes avec runbook, sonde externe |
| [Espace client](docs/11-espace-client.md) | Connexion déléguée, droits par groupe, publication du contenu sans accès à la forge |
| [IA d'exploitation](docs/12-ia-exploitation.md) | Colibri : tri et résumé des alertes, sans aucun pouvoir d'agir |
| [Résilience et preuves](docs/13-resilience.md) | Pannes couvertes, pool élastique, tests de chaos, tableau des preuves |

## Briques

| Domaine | Outils |
|---|---|
| Virtualisation | Proxmox VE, Proxmox Backup Server, ZFS |
| Isolation des sites | Kata Containers (Cloud Hypervisor) |
| Réseau et périmètre | OPNsense, Suricata, CrowdSec, Unbound, WireGuard, HAProxy |
| Accès | Teleport (édition Community, haute disponibilité sur etcd), Netbird auto-hébergé |
| Identité et secrets | Authentik (OpenID, passkeys), OpenBao |
| Web | Traefik, Coraza et OWASP CRS |
| Infra as code | OpenTofu, Ansible, étiquettes git signées |
| Chaîne d'approvisionnement | Gitea, BuildKit sans root, Trivy, cosign, zot |
| Observabilité | VictoriaMetrics, vmalert, Alertmanager, Grafana, Loki, Alloy, Wazuh |
| Sauvegardes et stockage | Proxmox Backup Server, WAL-G, Garage (S3) |
| Chiffrement | LUKS2 déverrouillé par TPM 2.0 (Clevis), Tang pour le hors-site |
| IA d'exploitation | colibrì (modèles « mélange d'experts » en local) |

## Légende des schémas

```mermaid
flowchart LR
    I(("Internet"))
    F{{"Pare-feu, routeur, VPN"}}
    H[["Hyperviseur ou stockage"]]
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
- **Tester pour de vrai** : redémarrage à froid, panne simulée, restauration de sauvegarde, coupure d'une machine.
  Plusieurs bugs n'étaient visibles qu'ainsi.
- **Toute modification risquée a un retour arrière automatique** (réseau, pare-feu, mises à jour) et une sauvegarde de
  l'état précédent.
- **Une brique n'entre que si elle est déclarée, surveillée et sauvegardée.** Moins de briques, c'est moins de mises à
  jour, d'alertes et de pannes à connaître.
- **Tout est documenté au fil de l'eau**, décisions et pièges compris.
