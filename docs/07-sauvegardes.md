# Sauvegardes

[← Sommaire](../README.md)

**Règle 3-2-1 : trois copies, deux supports, une hors site.** Et chaque sauvegarde est prouvée par une restauration
automatique chaque semaine : une sauvegarde ne compte qu'une fois sa restauration réussie.

```mermaid
flowchart LR
    subgraph HOME["Maison"]
        H1[["Hyperviseur façade"]]
        H2[["Hyperviseurs du cœur"]]
        H3[["Hyperviseur plateforme"]]
        DB["Bases de données"]
        S3["Stockage objet"]
        PBS[["Coffre<br/>serveur de sauvegarde"]]
        BANC["Banc de restauration"]
    end
    subgraph SITE2["Second site"]
        PBS2[["Coffre hors site"]]
    end
    USB[["Disque hors ligne<br/>chiffré, débranché"]]

    H1 == "écrit, sans pouvoir effacer" ==> PBS
    H2 == "écrit, sans pouvoir effacer" ==> PBS
    H3 == "écrit, sans pouvoir effacer" ==> PBS
    DB == "journal de transactions<br/>chiffré avant l'envoi" ==> S3
    PBS2 == "tire par WireGuard" ==> PBS
    PBS -. "copie mensuelle" .-> USB
    BANC -- "restaure, teste, détruit<br/>chaque semaine" --> PBS
```

## Le coffre

Une machine dédiée, qui ne fait tourner qu'un **Proxmox Backup Server**.

- **Un espace, un jeton et une clé par hôte.** Chaque hyperviseur sauvegarde dans son propre espace du coffre, avec un
  jeton qui peut **créer des sauvegardes, mais ni les élaguer, ni les supprimer, ni lire celles des autres étages**. Un
  hôte compromis ne peut pas effacer son passé. En cluster, ces clés auraient été partagées par tous les nœuds.
- **Chiffrement côté client**, une clé par hôte, gardée dans le coffre à secrets et sur papier hors ligne.
- **Vérification et ménage** faits par le serveur de sauvegarde lui-même.
- **Ne sauvegarder que l'irremplaçable** : runners, aperçus et images du registre se reconstruisent depuis git et la
  CI ; ils n'entrent pas au coffre, qui ne sature donc pas.

## Les bases à la minute près

Une copie nocturne de VM ne suffit pas pour une base qui change souvent. PostgreSQL envoie **son journal de
transactions en continu** (WAL-G) vers le stockage objet, **chiffré avant l'envoi** : un stockage compromis ne lit
rien. On revient à la minute choisie, pas seulement à la nuit d'avant.

## Le hors-site, tiré

Une machine sur un second site, derrière son propre petit pare-feu, fait tourner un serveur de sauvegarde qui **tire**
les copies du coffre par un tunnel WireGuard.

- **La maison ne peut pas effacer la copie hors site** : c'est le second site qui vient chercher.
- **Aucun port ouvert** sur le second site : le tunnel part de chez lui. Côté maison, ce pair n'atteint que le coffre,
  en lecture, et le serveur de déverrouillage, rien d'autre.
- **Son disque se déverrouille par le réseau** (Clevis et Tang) : il ne s'ouvre que s'il joint la maison. Un disque volé
  seul reste illisible ; une machine volée entière ne contient que des sauvegardes chiffrées dont la clé n'est pas
  là-bas, et son pair WireGuard est révoqué.
- **Première synchronisation à la maison**, avant le transport.

## La copie hors ligne

Chaque mois, une copie complète sur un disque USB chiffré, vérifiée, puis **le disque est débranché aussitôt** et rangé
ailleurs. Deux disques en rotation, pour qu'il y en ait toujours un hors de portée. C'est la seule copie qu'un
rançongiciel ne peut pas atteindre, même s'il prenait les deux serveurs de sauvegarde.

## Les clés qui tournent en rond

Les clés des sauvegardes vivent dans le coffre à secrets, lui-même sauvegardé chiffré. Si le cœur est perdu, **la copie
papier des clés** (sauvegardes, déverrouillage du coffre à secrets, phrases de chiffrement des disques) est la seule
sortie : une sauvegarde impossible à déchiffrer ne vaut rien.

**Test annuel** : restaurer tout le cœur sans le coffre à secrets, avec le papier seulement.

## Restaurer, pour de vrai

```mermaid
sequenceDiagram
    participant C as Minuteur
    participant B as Banc de restauration
    participant P as Coffre
    participant S as Coffre à secrets
    C->>B: lance l'exercice hebdomadaire
    B->>S: jeton en lecture et clés de déchiffrement, en mémoire seulement
    B->>P: restaure une VM tirée au sort
    B->>B: démarre la VM, teste le service
    alt le service répond
        B->>B: note la réussite dans le tableau des preuves
    else échec
        B->>C: alerte
    end
    B->>B: détruit la VM d'exercice
```

- **Le banc vit avec les joyaux**, sur une machine du cœur, puisqu'il lit toutes les sauvegardes. Il reçoit un jeton en
  lecture seule et les clés depuis le coffre à secrets à son réveil, jamais écrits sur disque.
- **Si le cœur a besoin de la machine pendant un exercice**, la VM d'exercice s'arrête d'abord.

## Ce qu'on peut perdre

| Étage | Perte maximale | Retour en service |
|---|---|---|
| Façade | aucune, tout est dans git | sites statiques : quelques minutes ; le reste : moins de 30 min |
| Cœur, bases | environ une minute | quelques minutes, par la machine jumelle |
| Cœur, coffre à secrets | un quart d'heure | quelques minutes, plus le déverrouillage |
| Plateforme | une journée | moins de 4 h |
| Coffre | rien à perdre ailleurs | depuis la copie hors site |
