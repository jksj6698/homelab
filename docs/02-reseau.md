# Réseau

[← Sommaire](../README.md)

## Une entrée sans port ouvert

Les noms de domaine pointent vers **un petit VPS de relais**. La maison n'apparaît pas dans le DNS et ne répond jamais
sur le port HTTPS : c'est elle qui ouvre un tunnel WireGuard sortant vers le VPS. Un **second VPS, chez un autre
hébergeur**, surveille de l'extérieur et garde une copie statique des sites.

```mermaid
flowchart LR
    VIS(["Visiteur"])
    subgraph V1["VPS 1 · relais"]
        HA["HAProxy en mode TCP<br/>lit seulement le nom demandé (SNI)"]
        HC["Contrôles de santé<br/>de chaque nœud et d'un site témoin"]
    end
    subgraph V2["VPS 2 · surveillance"]
        COPY["Copie statique des sites<br/>joignable par le relais seulement"]
        FILE["File chiffrée<br/>des formulaires"]
    end
    subgraph HOME["Maison"]
        FW{{"Pare-feu central"}}
        EDGE["Entrée du cluster<br/>sur chaque nœud"]
    end

    VIS -- "HTTPS" --> HA
    FW -- "tunnel WireGuard<br/>ouvert de l'intérieur" --> HA
    HA == "HTTPS + PROXY protocol" ==> EDGE
    HA -. "si la maison<br/>ne répond plus" .-> COPY
    COPY -. "formulaires" .-> FILE
    HC --- HA
```

- **Le relais ne déchiffre rien et ne détient aucune clé.** HAProxy lit le nom demandé et fait suivre : les clés TLS et
  le WAF restent à la maison. Le PROXY protocol transmet la vraie adresse du visiteur, acceptée de la seule adresse du
  tunnel ; l'entrée refuse une adresse privée ou d'infrastructure annoncée dans cet en-tête.
- **Bascule automatique** : après plusieurs échecs de suite sur les nœuds, le relais sert la copie statique du second
  VPS ; les formulaires partent alors dans une file chiffrée par clé publique, relue au retour. Le retour se fait seul
  après un temps de bonne santé.
- **Si le relais lui-même tombe** : il se reconstruit depuis git ; sinon, le DNS bascule vers la copie statique, ouverte
  au public dans ce seul mode.
- **Deux hébergeurs, deux comptes protégés par clé matérielle** : perdre l'un ne donne pas l'autre.

## Des zones étanches

Chaque étage vit dans son VLAN, avec un sous-réseau dimensionné au plus juste. Tout est refusé par défaut entre VLAN.

| Zone | Contenu |
|---|---|
| Accès | Teleport |
| Signature | poste de signature |
| Gestion | interfaces d'administration, coffre des sauvegardes, VM d'administration |
| Registre | paquets, images, miroir git |
| Développement | poste de développement |
| Proxy | proxy de sortie des serveurs |
| Portail | identité des clients, base, espace client |
| Entrée | les nœuds du cluster des sites |
| Cœur | dépôt de production, mots de passe, certificats, runner de confiance |
| Exploitation | SIEM, métriques, relais mail, actions sûres |
| Non fiable | forge de développement, aperçus, banc, seconde construction, IA |
| Usine | construction des images |
| Applications | outils internes |
| Parking | les ports de switch inutilisés |

Les règles du pare-feu, les pare-feu des VM et les politiques réseau du cluster sont **générés depuis une seule
matrice des flux**, versionnée dans git. Les règles du pare-feu central sont posées à la main, puis comparées chaque
nuit à la matrice.

## Une séparation jusque dans les switchs

- **Chaque port ne reçoit que les VLAN de sa machine.** Le VLAN natif des liens est un VLAN vide ; les ports libres
  sont rangés dans une zone sans route ; l'administration des switchs vit dans la zone de gestion.
- **Les Raspberry Pi du cluster sont alimentés sur secteur**, pas par le switch : une panne de switch coupe le réseau,
  pas le courant. Des ports sont préréglés sur l'autre switch pour une bascule rapide.

## Le pare-feu central

OPNsense reste la colonne vertébrale :

- **Routage entre zones**, en refus par défaut et journalisé. Un flux refusé inattendu remonte au SIEM : c'est un signal
  d'intrusion.
- **Suricata** sur les interfaces internes.
- **CrowdSec** : l'API centrale est sur le pare-feu ; le bouncer de l'entrée du cluster applique les bannissements avec
  la vraie adresse du visiteur. Les adresses d'infrastructure ne sont jamais bannies.
- **DNS** : résolveur local, avec une vue par zone ; les zones les plus exposées ne résolvent pas les noms internes.
- **WireGuard** : le tunnel du relais, l'accès de l'administrateur, et un pair de secours coupé par défaut.

## La matrice des flux

Ce qui n'est pas dans ce tableau est refusé et journalisé.

| De | Vers | Flux | Pourquoi |
|---|---|---|---|
| Internet | VPS 1 | HTTPS | le seul point public |
| VPS 1, par le tunnel | Entrée du cluster | HTTPS + PROXY protocol | servir les sites |
| Entrée du cluster | Portail, aperçus | HTTPS | espace client, aperçus pour les clients |
| Formulaires | Relais mail | mail | envoyer les messages des visiteurs |
| Nœuds du cluster | Registre | images, miroir git | tirer les images signées et l'état voulu |
| Espace client | Forge de développement | dépôt de contenu seulement | publier le contenu des clients |
| Poste de développement | Forge de développement, son proxy | HTTPS | écrire du code, jamais vers le cœur |
| Poste de signature | Forge de développement, dépôt de production | lecture, puis poussée SSH | relire puis signer |
| Dépôt de production | Registre | poussée | alimenter le miroir |
| Runner de confiance | Registre, API des hyperviseurs | signatures, pool limité de VM | autoriser les images, créer les VM |
| Usine | Registre, forge de développement, proxy | lecture, publication des images, dépendances | construire |
| Toutes les VM | Registre, SIEM | tirage ; journaux de l'agent | se mettre à jour, être surveillées |
| Exploitation | toutes les machines | métriques | la supervision tire les métriques |
| Serveurs | Proxy de sortie | HTTPS en liste blanche | le peu qui doit sortir |
| Exploitation, certificats, formulaires | VPS 2 | alertes, signal de vie, certificats courts, file | surveiller et basculer ; VPS 2 n'ouvre rien vers la maison |
| Hôtes | Coffre | sauvegarde, avec un jeton qui ne peut pas effacer | sauvegardes |
| Second site | Coffre | lecture, par WireGuard | copie hors site tirée |
| Poste d'administration | Teleport | HTTPS par le VPN | seule entrée d'administration |
| Teleport | toutes les zones | SSH, interfaces web | administration tracée |
| Exploitation | IA d'exploitation | copie des alertes, sens unique | l'IA n'a aucune sortie |

## Principes réseau

- **Jamais de ping pour tester une connectivité** : ICMP est coupé presque partout. Les tests se font en TCP ou au
  niveau applicatif, ce qui vérifie vraiment ce dont le service a besoin.
- **Une adresse fixe pour tout ce dont une règle dépend**, jusque dans les conteneurs : une adresse attribuée au
  démarrage peut changer et inverser silencieusement une règle de pare-feu.
- **Trois pare-feu à traverser** : le pare-feu central entre zones, le pare-feu de chaque VM ou de chaque nœud Talos, et
  les politiques Cilium entre charges dans le cluster.
