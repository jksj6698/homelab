# Espace client

[← Sommaire](../README.md)

Les clients disposent d'un espace en ligne pour gérer le contenu de leur site. C'est la partie la plus exposée après
les sites eux-mêmes : elle est conçue pour qu'une compromission y reste sans conséquence sur le reste. L'espace ne
détient aucun accès au code, ni aux dépôts de l'infra.

## Le portail

Le fournisseur d'identité (Authentik), sa base PostgreSQL et l'espace client tournent ensemble sur **le portail** :
une VM Talos d'un seul nœud, sur sa propre machine, dans sa propre zone.

- **Immuable** comme le cluster des sites : ni shell ni SSH, reconstruction depuis git.
- **Les droits du fournisseur d'identité sur les secrets du cluster sont coupés**, et un test négatif le vérifie.
- **La base est exportée chaque nuit hors de la VM**, tirée par le coffre, et sa restauration est essayée.

## Le chemin d'une requête

```mermaid
flowchart LR
    C(["Navigateur du client"])
    E["Entrée du cluster<br/>TLS, WAF"]
    PA{"Session validée par le<br/>fournisseur d'identité ?"}
    L["Connexion :<br/>passkey"]
    A["Espace client"]

    C --> E --> PA
    PA -- "non" --> L
    PA -- "oui" --> A
```

- **Aucune page avant la connexion** : la session est validée par le fournisseur d'identité avant la moindre requête.
- **Les en-têtes de sécurité sont fixés par l'entrée**, dont une politique de contenu stricte.
- **L'espace n'est joignable que par l'entrée** : aucune autre zone n'a de route vers lui.

## Connexion

L'application n'a pas de page de connexion propre : tout passe par le fournisseur d'identité, en OpenID (code
d'autorisation avec PKCE). Elle vérifie elle-même la signature du jeton, refuse les jetons non signés ou signés par un
secret partagé, et ne croit aucun en-tête d'identité ajouté en amont.

La session de l'espace tient dans un cookie restreint au domaine exact (préfixe `__Host-`), avec un refus par défaut.

## Droits

Les droits sont portés par des **attributs de groupe** chez le fournisseur d'identité : un attribut ouvre l'accès à un
site précis, un autre le rôle d'administration. Ajouter un client revient à créer un groupe, sans toucher à
l'application ni la redéployer. Sans attribut reconnu, la réponse est un refus.

## Publication du contenu

```mermaid
sequenceDiagram
    actor Cl as Client
    participant E as Espace client
    participant D as Dépôt de contenu
    participant U as Usine
    participant R as Runner de confiance
    participant F as Flux
    Cl->>E: modifie son contenu
    E->>D: commit, avec la clé propre à ce site
    U->>D: lit le contenu du site, construit l'image
    R->>R: vérifie que seuls des fichiers de contenu<br/>de ce site ont changé, signe
    R->>F: inscrit le nouveau condensat du site
    F->>F: met à jour la seule image de ce site
```

- **Du contenu, jamais du code** : textes en Markdown et images dans des formats limités ; ni composant, ni lien
  `javascript:` ou `data:`, ni lien symbolique, ni HTML brut.
- **Une clé par site** : l'espace écrit dans un dépôt de contenu avec une clé qui ne vaut que pour le dossier de ce site.
  L'usine et le runner de confiance n'acceptent cette clé que pour ce dossier.
- **Un compte de déploiement minuscule** : la seule chose que cette voie peut changer dans le cluster, c'est l'image
  des sites. Une politique d'admission l'impose en plus des droits.
- **Même chaîne que le reste** : construction fermée, analyses, deux signatures et admission (voir
  [chaîne de changement](06-ci-cd.md)).

Dans le pire des cas, un attaquant qui prendrait la main sur l'espace client ne pourrait faire publier que du contenu,
pour les sites de ce client, dans les formats autorisés : jamais de code, et aucun accès aux autres dépôts.

## Pendant une panne de la maison

Si la maison entière tombe, la copie statique du second VPS sert les sites ; les formulaires partent dans une file
chiffrée, relue au retour. **L'espace client ferme** pendant ce temps : aucune donnée client ne vit hors de la maison
(voir [résilience](13-resilience.md)).
