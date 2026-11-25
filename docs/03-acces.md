# Accès d'administration

[← Sommaire](../README.md)

**Teleport est la seule porte de l'administration.** Aucun SSH ni aucune interface d'administration n'est joignable
autrement, et tout ce qui passe par lui est tracé.

Trois briques, trois rôles séparés, et aucune ne vit sur la façade exposée :

| Brique | Rôle |
|---|---|
| Authentik | dit qui tu es (connexion unique, passkeys) |
| Teleport | décide qui administre quoi |
| OpenBao | détient les secrets |

Teleport (édition Community) a été préféré à JumpServer : un seul binaire, et des certificats de courte durée liés à
l'identité plutôt qu'un coffre de secrets à héberger, là où JumpServer demande 4 cœurs, 8 Go de RAM et 100 Go de
disque au minimum.

## Teleport en haute disponibilité

```mermaid
flowchart LR
    ADM(["Administrateur"])
    subgraph ACC["Zone d'accès · deux Raspberry Pi"]
        direction TB
        T1["Proxy + Auth<br/>Pi 1"]
        T2["Proxy + Auth<br/>Pi 2"]
    end
    subgraph ETCD["etcd · trois membres"]
        E1["Pi 1"]
        E2["Pi 2"]
        E3["Pi du registre"]
    end
    NODES["Serveurs<br/>VM et hyperviseurs"]
    LOG["Journaux<br/>et SIEM"]

    ADM --> T1
    ADM --> T2
    T1 --- ETCD
    T2 --- ETCD
    NODES -- "tunnel sortant" --> T1
    NODES -- "tunnel sortant" --> T2
    T1 -. "audit" .-> LOG
    T2 -. "audit" .-> LOG
```

- **Deux Pi identiques**, chacun avec un proxy et un service d'authentification : la même installation, et une bascule
  qui se passe toujours de la même façon.
- **L'état partagé vit dans etcd à trois membres** : un Pi peut tomber sans perte d'accès. Les trois membres ne
  redémarrent jamais la même nuit, et tournent sur SSD : une carte SD tue etcd en quelques semaines.
- **Le journal d'audit** reste en local sur chaque Pi et part vers les journaux centraux et le SIEM ; les
  enregistrements de session vont dans le stockage objet.
- **Mise à jour roulante**, un Pi puis l'autre.

## Comment se passe une connexion

```mermaid
sequenceDiagram
    actor A as Administrateur
    participant P as Proxy Teleport
    participant U as Auth Teleport
    participant N as Serveur
    Note over N,P: au démarrage, le serveur ouvre un tunnel sortant vers le proxy
    A->>P: connexion, clé physique ou passkey
    P->>U: vérifie l'identité
    U-->>A: certificat SSH de courte durée
    A->>P: tsh ssh serveur
    P->>N: session relayée dans le tunnel
    N-->>U: session enregistrée et journalisée
```

- **L'administration n'ouvre aucun port entrant** : chaque serveur ouvre lui-même un tunnel sortant vers le proxy, en
  épinglant l'autorité de certificats de Teleport. Chaque serveur reçoit son propre jeton d'enrôlement, supprimé dès que
  le serveur apparaît.
- **Pas de clé SSH personnelle à distribuer ni à révoquer** : l'accès repose sur des certificats de courte durée.
- **Interfaces web** : chaque interface d'administration a sa propre adresse derrière Teleport ; les nouvelles se
  déclarent dynamiquement, sans redémarrer le bastion.
- **Les hyperviseurs n'acceptent la gestion que depuis les Pi Teleport**, par leur pare-feu local, même à l'intérieur de
  la zone de gestion.

## Travailler de partout

L'accès à distance passe par **Netbird, auto-hébergé**, et il n'ouvre qu'une porte : celle de Teleport.

```mermaid
flowchart LR
    DEV(["Appareils autorisés"])
    REL["Relais Netbird<br/>sur les VPS<br/>ne voit que du WireGuard chiffré"]
    MGT["Gestion Netbird<br/>dans le cœur, connexion par Authentik"]
    TP["Teleport"]
    X["Tout le reste"]

    DEV == "WireGuard" ==> REL ==> TP
    DEV -. "inscription, passkey" .-> MGT
    DEV -- "refusé" --x X
```

- **La règle Netbird ne laisse joindre que Teleport**, rien d'autre.
- **Aucun agent Netbird sur les serveurs** : chaque agent ouvrirait un passage qui contourne le pare-feu central.
- **Le cerveau de Netbird vit à la maison**, dans le cœur, à côté du fournisseur d'identité qui sert sa connexion. Ni le
  service cloud de Netbird, ni la gestion sur le VPS : qui la prendrait pourrait ajouter ses propres machines au réseau.
- Depuis le réseau de la maison, Teleport reste joignable directement, mais seulement depuis les postes d'administration.

## Ne jamais rester à la porte

- **Indépendant du cœur** : la connexion à Teleport ne passe pas que par le fournisseur d'identité. Un compte
  administrateur local, avec clé physique, reste actif. Une panne du cœur ne ferme jamais la porte dont on a besoin pour
  le réparer.
- **Voie de secours** : si les deux Pi et etcd tombent, une console locale sur chaque machine et une clé SSH d'urgence,
  chiffrée et gardée hors ligne, acceptée seulement depuis le poste d'administration et journalisée. **Testée une fois
  par trimestre.**
- **Les mises à jour vérifient, avant tout redémarrage, que la machine restera joignable par Teleport** : service activé
  au démarrage, nom du bastion bien résolu, fichier `hosts` protégé contre cloud-init. Sinon, le redémarrage est annulé
  et une alerte part (voir [mises à jour](09-mises-a-jour.md)).
