# Résilience et preuves

[← Sommaire](../README.md)

Un nœud par étage ne laisse pas tout debout quand on débranche une machine, et l'architecture ne le prétend pas. Elle
choisit, panne par panne, ce qui reprend et en combien de temps, puis **le prouve par des exercices réguliers**.

## Les pannes couvertes

| Panne | Qui reprend | Ce qui marche |
|---|---|---|
| Un VPS d'entrée | l'autre VPS, déjà actif | tout, sans rien basculer ; le VPS mort se recrée depuis git |
| La façade seule | les VPS envoient vers la façade de secours du second site | les sites statiques tout de suite ; tout, une fois la façade réinstallée depuis git, en moins de 30 min |
| Une machine du cœur | sa jumelle relance les VM répliquées | tout, après quelques minutes ; le coffre à secrets attend son déverrouillage |
| La plateforme | restauration sur le pool élastique | la supervision revient en moins de 4 h ; les sites ne sont pas touchés |
| La maison entière (courant, fournisseur, pare-feu) | la façade de secours du second site, via les VPS | les sites statiques ; l'espace client est fermé, page de maintenance |
| Le coffre | la copie hors site | rien n'est perdu ailleurs |

## Le cœur et sa jumelle

```mermaid
flowchart LR
    subgraph CL["Cluster du cœur"]
        B[["Machine du cœur"]]
        B2[["Machine jumelle"]]
    end
    Q["Arbitre de quorum<br/>sur un Raspberry Pi"]
    B == "réplication ZFS<br/>bases : chaque minute<br/>le reste : régulièrement" ==> B2
    B --- Q
    B2 --- Q
```

- **Jamais deux bases actives à la fois.** Si la machine principale est seulement isolée du réseau, elle perd le quorum
  et son chien de garde la redémarre avant que la jumelle ne relance quoi que ce soit. C'est tout le rôle de l'arbitre.
- **Les identifiants dynamiques de base durent plusieurs heures**, bien plus que le temps de retour du cœur : une panne
  du cœur ne fait pas tomber le reste en cascade.
- **Le zéro coupure** demanderait de doubler chaque application ; trop lourd à tenir seul, il n'est pas visé.

## Le second site

Une machine derrière son propre pare-feu, avec deux VM séparées :

- **un serveur de sauvegarde** qui tire les copies du coffre (voir [sauvegardes](07-sauvegardes.md)) ;
- **une façade de secours** qui ne sert que les sites statiques, tirés du registre.

**Aucune donnée client ne vit hors de la maison** : pendant une bascule, l'espace client est fermé. Limite acceptée :
la façade exposée du second site partage sa machine avec la copie hors site, chiffrée mais effaçable ; le coffre de la
maison garde toujours la sienne.

## Le pool élastique

Le pool **dort par défaut** et ne s'allume que quand il sert : la même capacité de pointe que de gros serveurs toujours
allumés, pour une fraction des watts.

```mermaid
flowchart LR
    subgraph WAKE["Ce qui le réveille"]
        J["File de jobs CI<br/>qui s'allonge"]
        I["Incident ou rapport<br/>de l'IA d'exploitation"]
        N["Tâches de nuit<br/>scans complets"]
        D["Machine d'étage morte<br/>à restaurer"]
    end
    C["Contrôleur<br/>ne sait qu'allumer"]
    P[["Pool élastique<br/>racine remise à zéro<br/>au démarrage"]]
    OFF["S'éteint seul<br/>après inactivité"]

    J --> C
    I --> C
    N --> C
    D --> C
    C -- "réveil réseau<br/>ou prise pilotée" --> P --> OFF
```

- **Le contrôleur ne sait qu'allumer.** Il n'a aucun droit d'extinction : un attaquant qui le prend ne peut pas couper
  l'infra.
- **Chaque nœud s'éteint seul**, après un temps d'inactivité décidé localement.
- **Éphémère** : au démarrage, la racine revient à un instantané propre (retour arrière ZFS). Rien de la veille ne
  survit : c'est l'immuabilité là où elle ne coûte rien.
- **De confiance basse** : il exécute du code non fiable (CI), donc jamais à côté des joyaux. Quand il sert à restaurer
  une machine d'étage morte, il passe dans la zone de l'étage, ne fait rien d'autre, puis est réinstallé avant de
  reprendre le calcul.

## Les preuves

On ne gagne pas sur le budget, on gagne sur ce qui se mesure. Chaque promesse a une cible, une méthode et une
fréquence ; les résultats vivent dans un tableau Grafana.

| Preuve | Cible | Comment on mesure | Fréquence |
|---|---|---|---|
| Reconstruction depuis git | toute l'infra en moins de 4 h | exercice chronométré sur le pool élastique | trimestrielle |
| Restauration | 100 % de réussite | le banc restaure, teste, détruit | hebdomadaire |
| Perte de la façade | sites de retour en moins de 10 min | test de chaos : on coupe la façade | mensuelle |
| Bascule de site | sites statiques servis depuis le second site en quelques minutes | test de chaos : on coupe la box de la maison | trimestrielle |
| Bascule du cœur sans double écriture | la machine isolée redémarre seule, la jumelle ne relance qu'après | test de chaos : on débranche le câble | trimestrielle |
| Bases à la minute | base revenue à une minute choisie | exercice de restauration depuis le journal de transactions | trimestrielle |
| Reprise sans le coffre à secrets | cœur restauré avec la seule copie papier des clés | exercice sur le banc de restauration | annuelle |
| Clients cloisonnés | le site A ne joint jamais le site B | test automatique dans la CI | à chaque changement réseau |
| Évasion contenue | aucun accès au voisin | conteneur piégé dans une micro-VM, tentative de sortie | à chaque version de Kata |
| Aucune confiance entre hôtes | root sur un hôte ne donne rien sur les autres | depuis la façade : SSH, API Proxmox et sauvegarde vers les autres hôtes, tout refusé | mensuelle |
| Images signées en production | 100 % | vérification de signature au déploiement | continue |
| Dérive | aucun écart non expliqué | `tofu plan` et `ansible --check` | quotidienne |
| Délai de résumé | moins de 2 min | horodatage de l'alerte au digest | continue |
| Critiques ratées par l'IA | zéro | jeu d'alertes étiquetées | à chaque modèle |
| Voie de secours d'administration | entrer sans Teleport ni etcd | console locale et clé d'urgence | trimestrielle |
| Consommation au repos | sous 80 W | prises pilotées et Grafana | continue |

Une note de maturité ne compte que si une preuve datée la justifie.

## Les points de panne uniques, assumés

| Point | Parade |
|---|---|
| Le pare-feu central | configuration exportée automatiquement, et un pare-feu de secours montable en une demi-heure sur une autre machine ; pendant ce temps, les sites statiques passent par le second site |
| Le câble et le switch principal | les sites statiques passent par le second site |
| Le registre | les déploiements s'arrêtent, ce qui tourne continue |
| Le stockage objet | le retour à la minute des bases en dépend ; la sauvegarde nocturne reste |
| Le coffre à secrets | déverrouillage manuel, copie papier des clés |

Chacun a sa parade ou son délai de retour, et la supervision externe les surveille.
