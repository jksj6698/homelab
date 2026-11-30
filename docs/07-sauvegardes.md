# Sauvegardes

[← Sommaire](../README.md)

**Règle 3-2-1 : trois copies, deux supports, une hors site.** Et une sauvegarde ne compte qu'une fois sa
restauration réussie.

```mermaid
flowchart LR
    subgraph HOME["Maison"]
        H[["Hyperviseurs"]]
        ETCD["Instantané etcd<br/>du cluster"]
        EXP["Exports à part<br/>pare-feu, forge, Teleport,<br/>mots de passe, base du portail"]
        PBS[["Coffre<br/>serveur de sauvegarde"]]
        BANC["Banc de restauration<br/>zone sans route"]
    end
    subgraph SITE2["Second site"]
        PBS2[["Coffre hors site"]]
    end
    USB[["Disque hors ligne<br/>débranché"]]
    V2["VPS 2"]

    H == "écrit, sans pouvoir effacer" ==> PBS
    PBS == "tire, chiffré" ==> ETCD
    PBS == "tire, chiffré" ==> EXP
    PBS2 == "tire par WireGuard" ==> PBS
    PBS -. "copie mensuelle" .-> USB
    EXP -. "configuration du pare-feu" .-> V2
    BANC -- "restaure, teste, détruit" --> PBS
```

## Le coffre

Une machine dédiée, qui ne fait tourner qu'un **Proxmox Backup Server**, au niveau 0.

- **Chaque nuit**, avec une rétention en jours, en semaines et en mois, et une vérification chaque semaine.
- **Un espace, un jeton et une clé par hôte.** Chaque hôte écrit dans son propre espace, avec un jeton qui peut
  **créer des sauvegardes, mais ni les élaguer, ni les supprimer**. Un hôte compromis ne peut pas effacer son passé.
- **Chiffrement côté client**, une clé par hôte.

## Ce qui est sauvé à part

Certaines choses ne sont pas des VM ordinaires. Elles sont exportées **chiffrées à la source**, puis **tirées par le
coffre**, qui va les chercher avec une clé limitée à une seule commande :

| Quoi | Pourquoi à part |
|---|---|
| Configuration du pare-feu | le niveau 0 doit pouvoir se remonter seul ; copiée aussi sur le second VPS et sur une clé USB |
| Instantané etcd du cluster | le cluster est sans état : tout le reste se reconstruit depuis git |
| Export de la forge | dépôts, comptes et configuration, relus après chaque export |
| État de Teleport | rejoindre la porte d'administration sans la reconstruire |
| Coffre de mots de passe | export chiffré chaque semaine |
| Base du portail | export logique chaque nuit, hors de la VM |

Les configurations des nœuds du cluster vivent dans git, chiffrées : **un nœud se réinstalle en une vingtaine de
minutes** depuis un support de rechange.

## Le hors-site, tiré

Une machine sur un second site fait tourner un serveur de sauvegarde qui **tire** les copies du coffre par un tunnel
WireGuard, avec une rétention d'un an.

- **La maison ne peut pas effacer la copie hors site** : c'est le second site qui vient chercher, sans jamais propager
  une suppression, et en n'acceptant que des copies chiffrées et vérifiées.
- **Aucun accès d'administration entrant** sur le second site ; son état est remonté au second VPS.
- **Première synchronisation à la maison**, avant le transport.

## La copie hors ligne

Chaque mois, une copie sur un disque USB branché comme support amovible du serveur de sauvegarde, vérifiée, puis
**débranchée aussitôt** et rangée ailleurs. C'est la seule copie qu'un rançongiciel ne peut pas atteindre, même s'il
prenait les deux serveurs de sauvegarde.

## Les clés

**Une sauvegarde impossible à déchiffrer ne vaut rien.** Les clés de chiffrement des sauvegardes sont gardées en deux
endroits physiques, jamais avec la copie hors site. Un kit de secours scellé (fiches, copie du dépôt) est vérifié
chaque mois.

## Restaurer, pour de vrai

- **Chaque mois, le banc restaure automatiquement** des VM non critiques sur la machine élastique, dans une zone sans
  route, les démarre, teste le service, puis les détruit.
- **Chaque trimestre, une relève** : un étage entier (portail, cœur, exploitation ou accès, à tour de rôle) est relevé
  sur la machine élastique.
- **Chaque année, une reprise complète** depuis la seule copie hors site.
- **La restauration d'etcd est prouvée** : cluster effacé, puis remonté depuis l'instantané, avec ses objets témoins
  identiques.

## Ce qu'on peut perdre

| Étage | Perte maximale | Retour en service |
|---|---|---|
| Cluster des sites | aucune, tout est dans git et le registre | un nœud : une vingtaine de minutes ; les sites ne s'arrêtent pas |
| Portail | une nuit | une à deux heures, par relève |
| Cœur | une nuit | une à deux heures, par relève |
| Exploitation | une nuit | quelques heures, par relève ; les sites ne sont pas touchés |
| Coffre | rien à perdre ailleurs | depuis la copie hors site |
