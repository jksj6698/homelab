# Certificats

[← Sommaire](../README.md)

Deux familles de certificats, deux mécanismes :

| Famille | Émetteur | Durée | Où |
|---|---|---|---|
| Sites publics et interfaces | Let's Encrypt | quelques semaines, renouvelés bien avant l'échéance | façade, interfaces d'administration |
| Entre services | PKI interne du coffre à secrets | quelques jours | TLS mutuel entre services internes |

Dans les deux cas, **la clé privée ne quitte jamais sa machine**.

## Sites publics

Le reverse proxy de la façade obtient et renouvelle lui-même les certificats des sites. Les VPS d'entrée ne voient
jamais une clé : ils font suivre le trafic chiffré sans le déchiffrer (voir [réseau](02-reseau.md)).

## Interfaces internes : le relais de signature

Les interfaces internes utilisent de vrais certificats Let's Encrypt, obtenus par défi DNS : aucune machine interne n'a
besoin d'être joignable depuis internet. **Une seule machine détient les jetons de l'API DNS**, l'autorité de
signature. Les autres lui envoient une demande de signature.

```mermaid
sequenceDiagram
    participant H as Machine
    participant C as Autorité de signature
    participant L as Let's Encrypt
    participant O as API DNS du domaine
    H->>H: génère sa clé (EC P-256) et sa demande de signature
    H->>C: SSH, demande sur l'entrée standard
    Note over C: clé SSH limitée : adresse de la machine,<br/>commande forcée avec le seul nom autorisé
    C->>C: vérifie que la demande ne porte que ce nom
    C->>L: commande ACME
    L-->>C: défi DNS-01
    C->>O: publie l'enregistrement TXT
    L-->>C: certificat signé
    C-->>H: certificat et chaîne sur la sortie standard
    H->>H: installe, recharge le service
```

- **Une clé SSH par machine** sur l'autorité de signature, avec `restrict`, `from=` (l'adresse de la machine) et
  `command=` (le script de signature et le nom exact autorisé) : une machine ne peut faire signer que son propre nom.
- **Pare-feu local** : l'autorité de signature n'accepte que les machines autorisées à faire signer.
- **Clé du certificat en EC P-256**, jamais Ed25519 : Let's Encrypt la refuse pour un certificat serveur.

### Renouvellement

```mermaid
flowchart LR
    T["minuteur<br/>sur la machine"] --> Q{"expire dans<br/>moins de 30 jours ?"}
    Q -- non --> F["rien à faire"]
    Q -- oui --> K["nouvelle clé<br/>et demande de signature"]
    K --> S["SSH vers<br/>l'autorité de signature"]
    S --> V{"chaîne reçue<br/>et valide ?"}
    V -- oui --> I["installe,<br/>recharge à chaud"]
    V -- non --> A["garde le certificat en place,<br/>retour à l'ancienne paire,<br/>nouvel essai au passage suivant"]
```

Chaque renouvellement produit une nouvelle clé : une clé compromise ne survit pas au certificat suivant. Une alerte
d'échéance reste en filet de sécurité, avec plusieurs semaines de marge, pour une panne silencieuse du renouvellement.

## Entre services : des certificats de quelques jours

Les services internes se parlent en **TLS mutuel**, avec des certificats émis par la PKI du coffre à secrets (OpenBao) :

- **Durée de quelques jours** : un certificat volé expire vite, sans liste de révocation à tenir.
- **Chaque service s'authentifie** auprès du coffre avec son propre identifiant de machine, et n'obtient que les noms
  qui le concernent.
- **Renouvellement automatique** bien avant l'échéance ; une panne du coffre laisse plusieurs jours pour réagir avant
  qu'un certificat n'expire.
