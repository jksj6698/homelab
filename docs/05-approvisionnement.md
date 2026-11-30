# Approvisionnement

[← Sommaire](../README.md)

Les machines n'ont pas d'accès direct à internet. Elles trouvent ce dont elles ont besoin à deux endroits :

- **le registre**, sur un Raspberry Pi dédié : paquets, images signées, miroir git en lecture seule ;
- **le proxy de sortie**, pour le peu qui doit vraiment sortir, en liste blanche par classe de machine.

```mermaid
flowchart LR
    M["VM et hyperviseurs"]
    K["Nœuds du cluster"]
    subgraph R["Registre · Raspberry Pi"]
        ACNG["Cache de paquets"]
        ZOT["Registre d'images zot<br/>images, signatures, SBOM"]
        MIR["Miroir git<br/>lecture seule"]
    end
    PROD["Dépôt de production"]
    USINE["Usine"]
    PX{{"Proxy de sortie<br/>liste blanche par classe"}}
    NET(("Internet"))

    M -- "paquets" --> ACNG
    M -- "images signées" --> ZOT
    K -- "images signées" --> ZOT
    K -- "état voulu" --> MIR
    M -- "état voulu" --> MIR
    PROD == "poussée" ==> MIR
    USINE == "publie" ==> ZOT
    ACNG --> PX --> NET
```

| Service | Rôle |
|---|---|
| Cache de paquets | les paquets Debian et Proxmox de l'infra ; les signatures restent vérifiées sur chaque machine |
| Registre d'images (zot) | images construites par l'usine, avec leurs signatures, leur provenance et leur SBOM rangés à côté ; images tierces épinglées par condensat |
| Miroir git | copie en lecture seule du dépôt de production : les machines tirent leur état d'ici, jamais du dépôt lui-même |

## Le registre

- **Le dépôt de production pousse vers le miroir** ; le miroir refuse toute suppression d'étiquette.
- **Sur SSD**, jamais sur carte SD : c'est de l'état.
- **Il démarre avant les nœuds du cluster** dans l'ordre de reprise après coupure.
- **Point de panne assumé** : s'il tombe, les déploiements s'arrêtent, mais ce qui tourne continue.

## Le proxy de sortie

- **Une liste blanche par classe de machine** : un hyperviseur, une machine d'exploitation ou l'usine n'ont pas les
  mêmes destinations.
- **Un proxy à part pour le poste de développement**, dans la zone non fiable : ses destinations ne se mélangent pas à
  celles des serveurs.
- **Tout le reste est refusé et journalisé**, et les refus inattendus remontent au SIEM.

## Vérifier, toujours

- **Tout ce qui ne vient pas d'un dépôt de paquets signé est vérifié par empreinte**, comparée à la somme publiée par
  l'éditeur, et quand c'est possible à sa signature.
- **Les outils de la chaîne sont figés par condensat** et vérifiés à l'installation ; aucune action tierce n'est
  exécutée dans la construction.
- **Les dépendances s'installent sans exécuter leurs scripts**, et une nouvelle version attend quelques jours avant
  d'être prise : la plupart des paquets piégés sont retirés avant.
- **Une image n'est admise que si ses deux signatures sont valides** (voir [chaîne de changement](06-ci-cd.md)).

Un exemple de ce que ce modèle rattrape : un cache de paquets qui avait rangé des paquets sous le nom d'autres paquets.
Les signatures ont refusé les fichiers, rien de faux n'a été installé.
