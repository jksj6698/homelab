# Accès d'administration

[← Sommaire](../README.md)

**Teleport est la seule porte de l'administration.** Aucun SSH ni aucune interface d'administration n'est joignable
autrement, et tout ce qui passe par lui est tracé et enregistré.

Trois briques, trois rôles séparés, et aucune ne vit sur l'entrée exposée :

| Brique | Rôle |
|---|---|
| Teleport | décide qui administre quoi, pour combien de temps |
| Vaultwarden | garde les mots de passe des humains |
| SOPS et age | chiffrent les secrets des machines dans git |

Le fournisseur d'identité (Authentik) ne sert qu'aux clients : l'administration n'en dépend pas.

Teleport (édition Community) a été préféré à JumpServer : un seul binaire, et des certificats de courte durée liés à
l'identité plutôt qu'un coffre de secrets à héberger.

## Une machine dédiée

```mermaid
flowchart LR
    ADM(["Administrateur"])
    subgraph POSTE["Poste d'administration"]
        CPT["Compte système dédié<br/>navigateur Teleport et clé VPN seulement"]
    end
    FW{{"Pare-feu central<br/>VPN"}}
    subgraph ACC["Zone d'accès"]
        TP["Teleport<br/>petit x86 dédié"]
    end
    VMA["VM d'administration<br/>outils du cluster"]
    NODES["Serveurs, VM,<br/>interfaces web"]
    LOG["SIEM"]

    ADM --> CPT
    CPT -- "clé matérielle" --> FW --> TP
    TP -- "terminal web" --> VMA
    TP --> NODES
    TP -. "audit" .-> LOG
```

- **Une machine pour Teleport seul**, avec démarrage sécurisé et disque chiffré déverrouillé par la puce TPM.
- **Joignable par le VPN du pare-feu seulement**, et seulement depuis le poste d'administration.
- **Sur le poste, un compte système dédié** qui ne contient que le navigateur de Teleport et la clé VPN : la navigation
  de tous les jours ne partage rien avec l'administration.
- **Aucun client Teleport installé sur les postes** : les outils du cluster tournent dans une petite VM
  d'administration, ouverte par le terminal web de Teleport, avec des identités courtes.

## Comment se passe une connexion

```mermaid
sequenceDiagram
    actor A as Administrateur
    participant T as Teleport
    participant N as Serveur
    A->>T: connexion, clé matérielle et PIN
    T-->>A: certificat de courte durée
    A->>T: ouvre une session
    T->>A: nouvelle vérification de la clé
    T->>N: session relayée
    N-->>T: session enregistrée et journalisée
```

- **Clé matérielle à chaque session**, pas seulement à la connexion, avec un PIN exigé sur la clé. Deux clés sont
  inscrites, la seconde rangée à part.
- **Pas de clé SSH personnelle à distribuer ni à révoquer** : l'accès repose sur des certificats de courte durée.
- **Des rôles séparés** : lecture ; administration courante ; et le niveau 0 par un utilisateur Teleport à part, avec
  des sessions d'une heure et une alerte sur le téléphone à chaque ouverture.
- **Un poste perdu se verrouille en une commande**, préparée d'avance.

## Les machines aussi ont une identité

Les automates (actions sûres, renouvellement des certificats) obtiennent des **identités machine courtes** par tbot,
l'agent de Teleport : aucun jeton longue durée posé sur un disque.

## Ne jamais rester à la porte

- **Indépendant du reste** : Teleport ne dépend ni du fournisseur d'identité des clients, ni du cœur. Une panne du cœur
  ne ferme jamais la porte dont on a besoin pour le réparer.
- **Voie de secours** : un pair VPN coupé par défaut et la console locale des machines, avec des identifiants de
  secours gardés hors ligne. **Essayée chaque trimestre.**
- **Correctifs critiques de Teleport sous 48 h.**
- **Les mises à jour vérifient, avant tout redémarrage, que la machine restera joignable par Teleport** : service activé
  au démarrage, nom du bastion bien résolu, fichier `hosts` protégé contre cloud-init. Sinon, le redémarrage est annulé
  et une alerte part (voir [mises à jour](09-mises-a-jour.md)).
