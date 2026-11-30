# Certificats

[← Sommaire](../README.md)

Tous les certificats publics viennent de Let's Encrypt, par défi DNS. **Une seule machine du cœur détient le jeton de
l'API DNS** : ni le cluster, ni les VPS, ni les autres machines ne peuvent émettre de certificat.

| Pour | Clé | Comment le certificat arrive |
|---|---|---|
| Sites, dans le cluster | propre au cluster, distincte de toute autre | chiffré dans git, appliqué par Flux |
| Copie statique du second VPS | propre à la copie | certificats de quelques jours seulement |
| Interfaces internes | propre à chaque machine | relais de signature |

Dans tous les cas, **la clé d'une machine ne quitte jamais cette machine**, et l'autorité qui détient le jeton DNS ne
sert que des noms autorisés.

## Le domaine verrouillé

- **Compte du registrar et du DNS protégés par clé matérielle.**
- **Enregistrement CAA** : seul le compte ACME de l'infra peut obtenir un certificat, et seulement par défi DNS.
- **Jeton DNS limité** à la zone des défis ACME : volé, il ne permet pas de détourner le domaine.
- **Journaux de transparence des certificats surveillés** depuis le second VPS : un certificat émis ailleurs sonne.

## Les sites, sans identifiants dans le cluster

Le cluster n'a ni identifiants DNS ni sortie vers l'API du fournisseur DNS. La machine des certificats obtient le
certificat, **le chiffre elle-même** pour les clés du cluster et de l'administrateur, et seul le fichier chiffré
rejoint le dépôt. La clé du certificat ne passe jamais en clair par un poste.

```mermaid
sequenceDiagram
    participant C as Machine des certificats
    participant L as Let's Encrypt
    participant O as API DNS
    participant A as Poste de signature
    participant G as Dépôt de production
    participant F as Flux, dans le cluster
    C->>L: commande ACME
    L-->>C: défi DNS-01
    C->>O: publie l'enregistrement TXT
    L-->>C: certificat signé
    C->>C: chiffre certificat et clé (SOPS)
    C-->>A: fichier chiffré seulement
    A->>G: commit et étiquette signés
    F->>G: tire l'étiquette, vérifie, déchiffre, applique
```

Une alerte prévient bien avant l'échéance, puis une seconde, plus urgente, à quelques jours. Les durées de vie des
certificats publics raccourcissent : le renouvellement est donc un geste court et répété, pas un événement.

## Interfaces internes : le relais de signature

Les autres machines envoient leur demande de signature à la machine des certificats, qui commande le certificat pour
elles.

```mermaid
sequenceDiagram
    participant H as Machine
    participant C as Machine des certificats
    participant L as Let's Encrypt
    H->>H: génère sa clé (EC P-256) et sa demande de signature
    H->>C: SSH, demande sur l'entrée standard
    Note over C: clé SSH limitée : adresse de la machine,<br/>commande forcée avec le seul nom autorisé
    C->>C: vérifie que la demande ne porte que ce nom
    C->>L: commande ACME, défi DNS
    L-->>C: certificat signé
    C-->>H: certificat et chaîne sur la sortie standard
    H->>H: installe, recharge le service
```

- **Une clé SSH par machine** sur la machine des certificats, avec `restrict`, `from=` et `command=` : une machine ne
  peut faire signer que son propre nom.
- **Chaque renouvellement produit une nouvelle clé** : une clé compromise ne survit pas au certificat suivant.
- **En cas d'échec, le certificat en place est gardé** et un nouvel essai a lieu au passage suivant ; l'alerte
  d'échéance reste le filet de sécurité.
- **Clé du certificat en EC P-256**, jamais Ed25519 : Let's Encrypt la refuse pour un certificat serveur.
