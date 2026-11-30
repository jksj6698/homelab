# Architecture

[← Sommaire](../README.md)

L'infra tient en une idée : **chaque machine a un seul niveau de confiance, et ce qui vient de l'extérieur ne joint
jamais le cœur**. Les sites tournent dans un petit cluster Kubernetes immuable sur Raspberry Pi ; les services
internes sont répartis par étage sur des hyperviseurs autonomes ; le public n'entre que par un VPS qui aiguille sans
déchiffrer.

```mermaid
flowchart LR
    VIS(["Visiteurs des sites"])
    ADM(["Administrateur<br/>poste unique"])
    SIG(["Poste de signature<br/>clé matérielle"])
    NET(("Internet"))
    VPS1{{"VPS 1 · relais<br/>aiguillage par nom, sans déchiffrer"}}
    VPS2["VPS 2 · surveillance<br/>sondes, alertes, copie statique"]
    FW{{"Pare-feu central<br/>refus par défaut entre les zones"}}

    VIS --> NET --> VPS1
    VPS1 -- "tunnel ouvert<br/>de l'intérieur" --> FW
    VPS1 -. "si la maison<br/>ne répond plus" .-> VPS2
    ADM -- "VPN, vers<br/>Teleport seulement" --> FW

    subgraph EDGE["Cluster des sites · 3 Raspberry Pi, Talos"]
        direction TB
        RP["Entrée<br/>TLS, WAF, bannissements"] --> SITES["Sites et formulaires"]
    end
    subgraph PORT["Portail"]
        IDP["Identité des clients<br/>et espace client"]
    end
    subgraph CORE["Cœur"]
        direction TB
        PROD["Dépôt de production<br/>signé"]
        VW["Mots de passe<br/>et certificats"]
        RUN["Runner de confiance<br/>autorise, crée les VM"]
    end
    subgraph OPS["Exploitation"]
        OBS["SIEM, métriques, alertes<br/>actions sûres"]
    end
    subgraph FAB["Usine"]
        BUILD["Construction<br/>sans clé, sans réseau"]
    end
    subgraph REPO["Registre"]
        REG["Images, paquets,<br/>miroir git"]
    end
    subgraph COMP["Zone non fiable"]
        direction TB
        DEVF["Forge de dev<br/>et aperçus"]
        DEVM["Poste de développement"]
    end
    subgraph ACC["Accès · niveau 0"]
        TP["Teleport"]
    end
    subgraph VAULT["Coffre · niveau 0"]
        PBS[["Sauvegardes"]]
    end

    FW --> EDGE
    FW --> PORT
    FW --> CORE
    FW --> OPS
    FW --> FAB
    FW --> REPO
    FW --> COMP
    FW --> ACC
    FW --> VAULT
    SIG == "commits et étiquettes signés" ==> PROD
    PROD == "miroir" ==> REG
    OPS -- "alertes, signal de vie" --> VPS2
```

Seuls quatre parcours traversent l'infra de bout en bout : **les visiteurs vers l'entrée du cluster, l'administrateur
vers Teleport, le code signé vers le dépôt de production, les sauvegardes vers le coffre**. Tout le reste est refusé
entre zones, sauf les flux listés dans la [matrice des flux](02-reseau.md#la-matrice-des-flux).

## Les étages

| Étage | Ce qui y tourne | Isolation |
|---|---|---|
| Cluster des sites | entrée (Traefik, WAF Coraza, bouncer CrowdSec), sites, formulaires | trois Raspberry Pi sous Talos, système immuable, disques chiffrés ; un nœud peut tomber |
| Portail | fournisseur d'identité des clients, sa base, espace client | une VM Talos d'un seul nœud, sur sa propre machine |
| Cœur | dépôt de production, coffre de mots de passe, certificats, runner de confiance | une VM par rôle, sur sa propre machine |
| Exploitation | SIEM, métriques, alertes, relais mail, actions sûres, proxy de sortie des serveurs | VM sur sa propre machine |
| Usine | construction des images, en deux architectures | sa propre machine et sa propre zone ; aucune clé dans le conteneur de construction |
| Registre | cache de paquets, registre d'images, miroir git en lecture seule | un Raspberry Pi |
| Zone non fiable | forge de développement, runner d'aperçus, poste de développement | jamais de route vers le cœur, l'accès ou l'exploitation |
| Élastique | banc de restauration, seconde construction, aperçus, IA d'exploitation, relève d'un étage | machine x86 avec GPU ; ses VM s'arrêtent quand elle sert de relève |
| Accès | Teleport | petit x86 dédié, démarrage sécurisé, disque lié à la puce TPM |
| Coffre | serveur de sauvegarde, rien d'autre | machine dédiée |
| Signature | relecture et signature des changements | vieux portable dédié, éteint hors usage, ne joint pas Teleport |
| Second site | copie hors site des sauvegardes, tirée | une machine sans aucun accès d'administration entrant |

## Le niveau 0

Le pare-feu, le coffre des sauvegardes, Teleport, le runner de confiance, les switchs, le poste de signature et les
clés matérielles forment le **niveau 0** : ce qui, pris, donnerait tout le reste.

- **Il se change à la main**, selon une fiche, depuis le poste d'administration, à travers Teleport.
- **Aucune identité d'automate n'y touche** : le jeton d'infra as code ne voit ni les machines de niveau 0, ni la
  sienne ; les actions automatiques n'y vont jamais.
- **Chaque session de niveau 0 sonne** sur le téléphone de l'administrateur.

## Pourquoi pas de cluster Proxmox

Dans un cluster Proxmox, **root sur un nœud vaut root sur tous** : la configuration et les clés de root sont
partagées. Une évasion de VM sur un étage exposé donnerait alors le cœur. Les hyperviseurs sont donc **autonomes**,
pilotés ensemble par OpenTofu avec un jeton limité à un pool de VM.

**Le seul cluster est celui des sites** : trois nœuds du même niveau de confiance, qui ne portent que l'entrée et les
sites. Les lier ne donne rien de plus à un attaquant, et cela permet de perdre un nœud sans couper les sites.

## Les principes

| Principe | Mise en œuvre |
|---|---|
| Une clé matérielle avant la production | Commits et étiquettes signés par clé FIDO2 sur le poste de signature ; tout le reste est refusé. |
| Celui qui applique vérifie | Les VM et le cluster tirent eux-mêmes leur état signé ; aucun automate central n'a les droits partout. |
| Le code non fiable à part | Aperçus, forge de développement et poste de développement vivent dans une zone sans route vers le cœur. |
| Immuable là où c'est possible | Talos pour le cluster et le portail : pas de shell, pas de SSH, réinstallation depuis git. |
| Aucun port ouvert | Le public arrive par un VPS qui relaie sans déchiffrer ; la maison ouvre elle-même son tunnel. |
| Une seule porte d'administration | Teleport, depuis un seul poste ; plus une voie de secours coupée par défaut, essayée. |
| Sortie internet en liste blanche | Par un proxy de sortie, par classe de machine ; tout le reste est refusé et journalisé. |
| Sauvegarder sans pouvoir effacer | Chaque hôte écrit dans son espace du coffre, sans droit de supprimer ; la copie hors site est tirée. |
| Un budget d'entretien | Chaque brique a son coût en minutes par mois ; aucune brique nouvelle tant que le total dépasse le budget. |

Chaque principe a sa page, à commencer par le [réseau](02-reseau.md).
