# Résilience et preuves

[← Sommaire](../README.md)

L'architecture vise un **niveau professionnel sur les applications, pas sur la redondance** : pas de second site
actif, pas de pare-feu en double actif. Elle choisit, panne par panne, ce qui reprend et en combien de temps, puis
**le prouve par des exercices réguliers**.

## Les pannes couvertes

| Panne | Qui reprend | Ce qui marche |
|---|---|---|
| Un nœud du cluster | les deux autres | tout : l'entrée tourne sur chaque nœud, chaque site a deux répliques sur des nœuds distincts ; le nœud se réinstalle depuis git |
| Un switch | ports préréglés sur l'autre switch | les sites, par la copie statique pendant la bascule |
| Le relais d'entrée | reconstruit depuis git, ou DNS vers la copie statique | les sites statiques ; les formulaires en file chiffrée |
| La maison entière (courant, fournisseur d'accès, pare-feu) | la copie statique du second VPS | les sites statiques ; formulaires en file ; l'espace client fermé |
| Le pare-feu | disque de rechange préinstallé, puis pare-feu de secours à froid | quelques dizaines de minutes ; la copie statique sert pendant ce temps |
| Le portail, le cœur ou l'exploitation | la machine élastique, en mode relève | une à quelques heures |
| Le coffre | la copie hors site | rien n'est perdu ailleurs |

## Le cluster des sites

- **Trois nœuds, dont un peut tomber** : etcd garde son quorum, l'entrée tourne sur chaque nœud, les sites ont deux
  répliques et un budget de perturbation.
- **Un nœud de rechange est prêt**, avec son support : il se réinstalle depuis git en une vingtaine de minutes.
- **Si le quorum est perdu**, une fiche décrit la reprise depuis l'instantané etcd, et elle a été jouée pour de vrai.

## Le mode relève

La **machine élastique** porte en temps normal le banc, les aperçus et le poste de développement. En **mode relève**,
elle arrête ses VM élastiques, branche les zones prévues et relance l'étage tombé depuis les sauvegardes.

- Le portail et le cœur reviennent en une à deux heures, l'exploitation en quelques heures.
- **Exercice chaque trimestre, à tour de rôle** : portail, cœur, exploitation, accès.

## Pendant que la maison est noire

```mermaid
flowchart LR
    VIS(["Visiteur"])
    V1{{"VPS 1 · relais"}}
    HOME["Maison<br/>injoignable"]
    COPY["VPS 2 · copie statique<br/>certificats de quelques jours"]
    Q["File chiffrée<br/>des formulaires"]

    VIS --> V1
    V1 -. "nœuds en échec" .-x HOME
    V1 == "bascule automatique" ==> COPY
    COPY -- "formulaires,<br/>clé publique seulement" --> Q
```

- **La copie garde la dernière version saine de chaque site**, et la bascule se fait site par site.
- **Les formulaires sont chiffrés à l'arrivée** avec une clé publique : le VPS ne peut pas les relire. Ils sont relus
  au retour de la maison.
- **Le retour est automatique** après un temps de bonne santé.

## Les portes de validation

Avant d'accueillir un client, chaque mécanisme passe une **porte**, avec un seuil chiffré :

| Porte | Ce qui est prouvé |
|---|---|
| Démarrage des Raspberry Pi | dix coupures de courant franches sous charge, pendant des écritures, sans rien perdre ; une mise à jour A/B réussie |
| Disque d'etcd | latence d'écriture synchrone sous un seuil fixé, mesurée sous charge, avec une alerte au-delà |
| Charge de l'entrée | la chaîne complète (relais, tunnel, entrée, WAF, site) tient dix fois le pic observé, sous un seuil de latence et de processeur |
| Restauration d'etcd | cluster effacé puis remonté depuis l'instantané, objets témoins identiques |
| Signatures | une image signée une seule fois, ou pas du tout, est refusée |
| Anti-retour | une version plus ancienne, ou un ancien commit présenté sous un nouveau numéro, est détecté et sonne |
| Alertes | dix événements de test arrivent jusqu'au téléphone |
| Relève | un étage relevé sur la machine élastique dans le temps annoncé |
| Reprise complète | toute l'infra remontée depuis la seule copie hors site |
| Entretien | le temps passé, mesuré chaque semaine, reste dans le budget |

Une porte qui échoue a son **repli écrit d'avance** : changer de support, alléger le WAF, ou passer les nœuds sur des
machines x86 sans changer le reste.

## Engagements

- **99,5 % de disponibilité**, hors maintenance annoncée ;
- **24 h de données perdues au plus** ;
- **reprise en un jour ouvré** au pire.

Ils sont écrits, et les exercices ci-dessus servent à vérifier qu'on peut les tenir.

## Faire évoluer sans tout refaire

Kubernetes et Talos acceptent des nœuds arm64 et x86 dans le même cluster, et toutes les images sont déjà construites
pour les deux. Passer aux x86 se fera donc **un nœud à la fois** : en joindre un, vider un Raspberry Pi, le retirer,
recommencer. Les sites restent servis tout du long.
