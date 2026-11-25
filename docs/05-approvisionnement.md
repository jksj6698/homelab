# Approvisionnement

[← Sommaire](../README.md)

Les machines n'ont pas d'accès direct à internet. Elles trouvent ce dont elles ont besoin à deux endroits :

- **le registre**, sur un Raspberry Pi dédié : images de conteneurs signées, cache des paquets, fichiers vérifiés ;
- **le proxy de sortie**, pour le peu qui doit vraiment sortir, en liste blanche par classe de machine.

```mermaid
flowchart LR
    M["Machines<br/>et hyperviseurs"]
    subgraph R["Registre · Raspberry Pi"]
        ACNG["Cache de paquets"]
        REL["Relais de fichiers<br/>vérifiés par empreinte"]
        ZM["Miroirs d'images"]
        ZI["Registre interne zot<br/>images signées, SBOM, scan CVE"]
    end
    PX{{"Proxy de sortie<br/>liste blanche par classe"}}
    NET(("Internet"))
    B["Runners CI"]

    M -- "APT" --> ACNG
    M -- "agents, binaires" --> REL
    M -- "images tierces" --> ZM
    M -- "images maison,<br/>signature vérifiée" --> ZI
    B -- "publie les images signées" --> ZI
    ACNG --> PX
    ZM --> PX
    REL -. "téléchargés et vérifiés<br/>avant publication" .-> PX
    PX --> NET
```

| Service | Rôle |
|---|---|
| Cache de paquets | tous les paquets Debian et Proxmox de l'infra ; les signatures APT restent vérifiées sur chaque machine |
| Relais de fichiers | agents de sécurité, binaires, modèles ; chaque fichier est publié avec son empreinte |
| Miroirs d'images | les grands registres publics, en cache local |
| Registre interne (zot) | images construites par la CI, avec leur signature et leur SBOM rangés à côté ; scan des CVE intégré |

## Le registre

- **zot** garde les signatures cosign et les SBOM à côté des images, et **scanne lui-même les vulnérabilités**, avec
  une base mise à jour par le proxy de sortie.
- **Sur SSD**, jamais sur carte SD : c'est de l'état.
- **Point de panne assumé** : s'il tombe, les déploiements s'arrêtent, mais ce qui tourne continue.

## Le proxy de sortie

- **Une liste blanche par classe de machine** : un hyperviseur, une machine de la plateforme ou un runner CI n'ont pas
  les mêmes destinations.
- **Tout le reste est refusé et journalisé**, et les refus inattendus remontent au SIEM.
- **Une alerte de volume sortant** surveille l'exfiltration.

## Vérifier, toujours

- **Tout ce qui ne vient pas d'APT est vérifié par empreinte** avant d'être publié, puis à nouveau sur la machine qui
  l'installe.
- **Une release tierce est comparée à la somme publiée par l'éditeur**, jamais choisie sur son seul nom de fichier.
- **Une image n'est déployée que si sa signature est valide** (voir [CI/CD](06-ci-cd.md)).

Un exemple de ce que ce modèle rattrape : un cache de paquets qui avait rangé des paquets sous le nom d'autres paquets.
Les signatures ont refusé les fichiers, rien de faux n'a été installé.
