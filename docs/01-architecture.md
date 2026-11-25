# Architecture

[← Sommaire](../README.md)

L'infra tient en une idée : **la frontière se durcit avec l'exposition**. Quatre étages physiques, chacun sur sa
propre machine, derrière un seul pare-feu central ; l'accès d'administration et le registre sur des Raspberry Pi ; un
pool de calcul qui dort ; et, pour le public, deux petits VPS qui ne font qu'aiguiller.

```mermaid
flowchart LR
    VIS(["Visiteurs des sites"])
    ADM(["Administrateur"])
    NET(("Internet"))
    VPS{{"Deux VPS d'entrée<br/>aiguillage par nom, sans déchiffrer"}}
    FW{{"Pare-feu central<br/>refus par défaut entre les zones"}}

    VIS --> NET --> VPS
    VPS -- "tunnel ouvert<br/>de l'intérieur" --> FW
    ADM -- "accès à distance<br/>vers Teleport seulement" --> FW

    subgraph EDGE["Façade (Edge)"]
        direction TB
        RP["Reverse proxy<br/>TLS et WAF"] --> KATA["Hôte Kata<br/>une micro-VM par site client"]
    end
    subgraph CORE["Cœur (Core) · deux machines jumelles"]
        direction TB
        IDP["Identité"]
        SEC["Secrets"]
        GIT["Forge Git"]
        DB["Bases de données"]
    end
    subgraph PLAT["Plateforme"]
        direction TB
        OBS["Métriques, journaux, SIEM"]
        APP["Applications internes"]
        S3["Stockage objet"]
    end
    subgraph VAULT["Coffre"]
        PBS[["Serveur de sauvegarde"]]
    end
    subgraph PI["Raspberry Pi"]
        direction TB
        TP["Teleport ×2"]
        REG["Registre et cache<br/>de paquets"]
        DEVS["Poste de développement"]
    end
    subgraph ELA["Pool élastique · endormi"]
        CALC[["Calcul à la demande<br/>CI, IA, restauration"]]
    end

    FW --> EDGE
    FW --> CORE
    FW --> PLAT
    FW --> VAULT
    FW --> PI
    FW -.-> ELA
```

Seuls trois parcours traversent l'infra de bout en bout : **les visiteurs vers la façade, l'administrateur vers
Teleport, les sauvegardes vers le coffre**. Tout le reste est refusé entre étages, sauf les flux listés dans la
[matrice des flux](02-reseau.md#la-matrice-des-flux).

## Les étages

| Étage | Ce qui y tourne | Isolation | Toujours allumé |
|---|---|---|---|
| Façade | reverse proxy et WAF, sites clients | une VM pour le proxy, une micro-VM Kata par site | oui |
| Cœur | identité, secrets, forge, bases de données, espace client | une VM par service sensible ; deux machines jumelles en cluster | oui |
| Plateforme | SIEM, métriques et journaux, stockage objet, applications internes | des VM seulement ; les conteneurs vivent dans une VM « applis » | oui |
| Coffre | serveur de sauvegarde, rien d'autre | machine dédiée | oui |
| Accès | Teleport en haute disponibilité, membres etcd | deux Raspberry Pi identiques | oui |
| Registre | registre d'images et cache de paquets, scans de vulnérabilités | un Raspberry Pi | oui |
| Développement | poste de développement partagé | un Raspberry Pi seul : il exécute du code venu d'internet | oui |
| Élastique | runners CI, IA d'exploitation lourde, banc de restauration | machine x86 puissante, remise à zéro à chaque démarrage | à la demande |
| Second site | copie hors site des sauvegardes, façade de secours pour les sites statiques | une machine derrière son propre pare-feu | oui |

## Pourquoi pas de cluster

Dans un cluster Proxmox, **root sur un nœud vaut root sur tous** : la configuration et les clés SSH de root sont
partagées. Une évasion de VM sur la façade donnerait alors le cœur. Comme chaque VM est épinglée à son étage, le cluster
n'apporterait ni bascule ni migration utile : les étages sont donc des hôtes **autonomes**, pilotés ensemble par
OpenTofu avec un jeton par hôte.

**Une seule exception : le cœur.** Ses deux machines sont du même niveau de confiance ; les lier ne donne rien de plus à
un attaquant. Elles forment un cluster à deux, avec un arbitre de quorum sur un Raspberry Pi et une réplication ZFS
continue. Si l'une tombe, l'autre relance les VM en quelques minutes (voir [résilience](13-resilience.md)).

## Les principes

| Principe | Mise en œuvre |
|---|---|
| L'isolation suit l'exposition | Micro-VM pour les sites clients, une VM par service sensible, conteneurs seulement à l'intérieur de VM. Aucun conteneur sur un hyperviseur. |
| Aucune confiance entre hôtes | Pas de cluster hors du cœur, aucune clé partagée ; un hôte n'accepte la gestion que depuis Teleport. |
| Aucun port ouvert | Le public arrive par des VPS qui relaient sans déchiffrer ; la maison ouvre elle-même ses tunnels. |
| Une seule porte d'administration | Teleport, en haute disponibilité ; plus une voie de secours locale, testée. |
| Tout dans git, signé | Machines, configurations, règles d'alerte, tableaux de bord : un nœud n'applique que des étiquettes signées. |
| Une image n'arrive en production que signée | Construite par la CI, scannée, signée ; vérifiée au moment du déploiement. |
| Sortie internet en liste blanche | Par un proxy de sortie, par classe de machine ; tout le reste est refusé et journalisé. |
| Sauvegarder sans pouvoir effacer | Chaque hôte écrit dans son espace du coffre, sans droit d'élaguer ni de supprimer ; la copie hors site est tirée. |
| Chiffrement intégral, redémarrage sans humain | Disques chiffrés, déverrouillés au démarrage par la puce TPM ; seul le coffre à secrets attend un humain. |
| Dormir par défaut | Le pool élastique ne s'allume que pour un job, un incident ou un exercice, puis s'éteint seul. |

Chaque principe a sa page, à commencer par le [réseau](02-reseau.md).
