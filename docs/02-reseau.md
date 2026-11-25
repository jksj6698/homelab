# Réseau

[← Sommaire](../README.md)

## Une entrée sans port ouvert

Les noms de domaine pointent vers **deux petits VPS, chez deux hébergeurs européens différents**. Le DNS donne les deux
adresses : si l'un tombe, les navigateurs essaient l'autre, sans rien basculer. La maison n'apparaît plus dans le DNS
et n'ouvre **aucun port** : c'est elle qui ouvre un tunnel WireGuard sortant vers chaque VPS.

```mermaid
flowchart LR
    VIS(["Visiteur"])
    subgraph VPS["VPS d'entrée ×2"]
        HA["HAProxy en mode TCP<br/>lit seulement le nom demandé (SNI)"]
        PROT["Bannissements CrowdSec, liste des noms servis,<br/>limites par adresse, anti-DDoS de l'hébergeur"]
    end
    subgraph HOME["Maison"]
        FW{{"Pare-feu central"}}
        EDGE["Façade<br/>TLS, WAF, sites"]
    end
    subgraph SITE2["Second site"]
        FW2{{"Pare-feu du second site"}}
        EDGE2["Façade de secours<br/>sites statiques"]
    end

    VIS -- "HTTPS" --> HA
    FW -- "tunnel WireGuard<br/>ouvert de l'intérieur" --> HA
    FW2 -- "tunnel WireGuard<br/>ouvert de l'intérieur" --> HA
    HA == "HTTPS + PROXY protocol<br/>en priorité" ==> EDGE
    HA -. "si la maison<br/>ne répond plus" .-> EDGE2
    PROT --- HA
```

- **Le VPS ne déchiffre rien.** HAProxy lit le nom demandé et fait suivre : les clés TLS et le WAF restent à la maison.
  Le PROXY protocol transmet la vraie adresse du visiteur à CrowdSec et au fournisseur d'identité.
- **Un point de passage, pas une porte** : côté maison, le tunnel n'atteint que le port HTTPS de la façade ; côté
  second site, celui de la façade de secours. Rien d'autre.
- **Des protections sans déchiffrement** : bannissements CrowdSec partagés appliqués en nftables, liste blanche des
  noms servis, limites de connexions et de rythme par adresse, anti-DDoS de l'hébergeur.
- **Sans état** : sa configuration vit dans git et il se recrée en quelques minutes, sur une adresse réservée chez
  l'hébergeur, sans toucher au DNS.

## Des zones étanches

Chaque étage vit dans son VLAN, avec un sous-réseau dimensionné au plus juste. Tout est refusé par défaut entre VLAN.

| Zone | Contenu |
|---|---|
| Gestion | interfaces d'administration des hyperviseurs de confiance |
| Gestion de la façade | celle de la façade, à part puisqu'elle est exposée |
| Façade | reverse proxy et hôte Kata |
| Cœur | identité, secrets, forge, bases |
| Plateforme | observation, stockage objet, applications internes |
| Coffre | serveur de sauvegarde |
| Accès | les Raspberry Pi Teleport |
| Registre | registre d'images et cache de paquets |
| Développement | poste de développement |
| Élastique | pool de calcul à la demande |
| Objets connectés | prises pilotables, mesure de consommation |
| Maison, invités, TV | réseaux domestiques, hors infra |

## Une séparation jusque dans les switchs

```mermaid
flowchart LR
    FW{{"Pare-feu central"}}
    subgraph SW1["Switch 2,5 Gb/s"]
        P1["mini-PC des étages<br/>et pool élastique"]
    end
    subgraph SW2["Switch PoE"]
        P2["Raspberry Pi<br/>accès, registre, développement"]
    end
    FW -- "toutes les zones,<br/>étiquetées" --> SW1
    SW1 -- "seulement les zones des Pi" --> SW2
```

- **Chaque port ne reçoit que les VLAN de sa machine.** Le VLAN natif des liens est un VLAN vide ; l'administration des
  switchs vit dans la zone de gestion.
- **Le switch des Pi ne voit jamais la façade, le cœur ni le coffre** : le lien entre les deux switchs ne transporte que
  les zones des Pi.

## Le pare-feu central

OPNsense reste la colonne vertébrale :

- **Routage entre zones**, en refus par défaut et journalisé. Un flux refusé inattendu remonte au SIEM : c'est un signal
  d'intrusion.
- **Suricata** en prévention sur le lien qui porte les VLAN.
- **CrowdSec** : les machines ne font que détecter ; l'API centrale et le bouncer sont sur le pare-feu, qui bloque
  l'adresse pour toute l'infra.
- **DNS** : résolveur local avec listes de blocage, requêtes vers l'extérieur chiffrées, DNS sur HTTPS bloqué en
  sortie pour que personne ne contourne le filtrage. Les zones les plus exposées ne résolvent pas les noms internes.

## La matrice des flux

Ce qui n'est pas dans ce tableau est refusé et journalisé.

| De | Vers | Flux | Pourquoi |
|---|---|---|---|
| Internet | VPS d'entrée | HTTPS | le seul point public |
| VPS, par le tunnel | Façade, reverse proxy | HTTPS + PROXY protocol | seul flux accepté depuis le VPS |
| Maison, second site | VPS | WireGuard sortant | tunnels ouverts de l'intérieur |
| Reverse proxy | Hôte Kata | HTTP interne | servir les sites clients |
| Façade | Cœur, identité | HTTPS | vérification des sessions |
| Plateforme | toutes les machines | métriques | la supervision tire les métriques |
| Toutes les machines | Plateforme | journaux, agent SIEM | envoi des journaux et des alertes |
| Toutes les machines | Registre | HTTPS | tirer les images signées et les paquets |
| Runners CI | Registre, forge | publication d'images, lecture du code | construire |
| Toutes les machines | Forge | HTTPS en lecture seule | réconciliation GitOps |
| Hyperviseurs | Coffre | sauvegarde, avec un jeton qui ne peut pas effacer | sauvegardes |
| Bases, Teleport | Stockage objet | S3 en TLS | journal de transactions chiffré, enregistrements de session |
| Banc de restauration | Coffre, secrets | lecture | exercice de restauration hebdomadaire |
| Coffre hors site | Coffre | lecture, par WireGuard | copie hors site tirée |
| Poste d'administration, appareils autorisés | Teleport | HTTPS | seule entrée d'administration |
| Teleport | toutes les machines | SSH, interfaces web | administration tracée |
| Hyperviseurs | autres hyperviseurs | aucun | aucune confiance entre hôtes |
| Plateforme, contrôleur | Élastique, objets connectés | réveil réseau, prises | réveiller le pool |
| IA d'exploitation | notifications | mail, ntfy | aucun autre flux sortant |
| Toutes les machines | Internet | proxy de sortie seulement | liste blanche par classe de machine |

## Principes réseau

- **Jamais de ping pour tester une connectivité** : ICMP est coupé presque partout. Les tests se font en TCP ou au
  niveau applicatif, ce qui vérifie vraiment ce dont le service a besoin.
- **Une adresse fixe pour tout ce dont une règle dépend**, jusque dans les conteneurs : une adresse attribuée au
  démarrage peut changer et inverser silencieusement une règle de pare-feu.
- **Un pare-feu local sur chaque hôte**, en plus du pare-feu central : l'interface web et SSH d'un hyperviseur
  n'acceptent que les Raspberry Pi Teleport, même à l'intérieur de la zone de gestion.
