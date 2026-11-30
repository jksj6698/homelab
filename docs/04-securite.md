# Sécurité

[← Sommaire](../README.md)

Face à des attaquants outillés qui sondent tout pour pas cher, l'architecture ne compte sur aucune obscurité :
**surface minimale, frontières dures, détection rapide**. Chaque étape d'une attaque rencontre au moins deux parades
indépendantes : si l'une cède, l'autre tient.

## L'isolation suit l'exposition

```mermaid
flowchart TB
    subgraph A["Cluster des sites · le plus exposé"]
        direction LR
        E["Entrée<br/>sans jeton d'API"]
        S1["site<br/>non-root, lecture seule"]
        S2["site<br/>non-root, lecture seule"]
        E --> S1
        E --> S2
    end
    subgraph U["Zone non fiable"]
        direction LR
        P["aperçus<br/>bac à sable gVisor"]
        F["forge de dev"]
        D["poste de dev"]
    end
    subgraph C["Cœur · les joyaux"]
        direction LR
        V1["VM dépôt de production"]
        V2["VM mots de passe,<br/>certificats"]
        V3["VM runner de confiance"]
    end
    U -- "aucune route" --x C
```

- **Le cluster des sites est immuable.** Talos n'a ni shell, ni SSH, ni gestionnaire de paquets ; un nœud suspect se
  réinstalle depuis git. Les disques sont chiffrés.
- **Le code non fiable a sa zone.** Les aperçus des projets tournent dans une VM Talos à part, chaque pod dans un bac à
  sable gVisor imposé par l'admission. La forge de développement et le poste de développement y vivent aussi. Rien de
  cette zone ne joint le cœur.
- **Le cœur : une VM par rôle**, sur un hyperviseur qui ne porte rien d'autre.
- **Sites dynamiques** (bases de données, code tiers) : un nœud x86 dédié, chaque site dans sa micro-VM Kata avec son
  propre noyau, et sa propre base hors du cluster. Les sites statiques n'en ont pas besoin.

## Dans le cluster

- **Pod Security `restricted` partout** (sauf l'agent de détection qui en a besoin) : non-root, racine en lecture seule,
  capacités retirées, seccomp par défaut, aucun jeton de compte de service sans besoin.
- **Cilium refuse par défaut**, en entrée et en sortie, charge par charge. Son proxy L7 permet des règles au niveau
  HTTP. L'entrée ne joint que les sites, les formulaires, le portail et les aperçus.
- **L'entrée n'a aucun jeton d'API Kubernetes** : prise, elle ne lit aucun secret du cluster.
- **Kyverno à l'admission** : une image n'est admise que si elle porte **deux signatures** distinctes (« construite »
  par l'usine, « autorisée » par le runner de confiance), ainsi que sa provenance et son SBOM. L'image est épinglée par
  condensat. Des tests négatifs vérifient que l'admission refuse vraiment.
- **Falco** sur chaque nœud, et l'audit de l'API Kubernetes envoyé à un collecteur hors du cluster : lecture de secret,
  `exec`, changement de droits ou de politique, image inconnue, sortie refusée.

## Clients cloisonnés entre eux

- **Un espace de noms par client**, avec ses limites de processeur et de mémoire : un client attaqué ou surchargé ne
  gêne pas les autres.
- **Aucun trafic d'un site vers un autre** : seule l'entrée les joint.
- **Une base par client** pour les sites dynamiques, joignable par ce seul site, sur son seul port.

## Défense en profondeur

| Étape d'attaque | Ce que tente l'attaquant | Parades |
|---|---|---|
| Accès initial | exploiter un site ou un service exposé | une seule entrée, WAF Coraza, CrowdSec, Suricata, passkeys, images analysées |
| Exécution | lancer du code dans un conteneur | racine en lecture seule, non-root, Falco, images sans shell |
| Persistance | s'installer durablement | système immuable, seuls les commits signés s'appliquent, dérive contrôlée chaque nuit |
| Élévation de privilèges | sortir du conteneur | Pod Security `restricted`, seccomp, capacités retirées, Kata pour le code tiers |
| Mouvement latéral | rebondir vers le cœur | zones en refus par défaut, Cilium, hôtes autonomes sans clé partagée, gestion seulement par Teleport |
| Vol d'identifiants | récupérer des secrets | aucun jeton dans l'entrée, secrets chiffrés dans git, identités machine courtes, jetons pièges |
| Chaîne d'approvisionnement | glisser du code dans une image | relecture complète, clé matérielle, construction sans réseau, deux signatures, seconde construction |
| Exfiltration | sortir des données | proxy de sortie en liste blanche, DNS filtré, sorties refusées surveillées |
| Impact | chiffrer, effacer | sauvegardes sans droit d'effacement, copie hors site tirée, copie hors ligne |
| Manipulation de l'IA | tromper l'IA d'exploitation par les journaux | aucune action possible, aucun droit de faire taire une alerte |

## Hôtes

- **Démarrage sécurisé et disques liés à la puce TPM** sur les machines x86 : un disque volé reste illisible, et le
  disque ne se déverrouille pas seul si la chaîne de démarrage a changé.
- **Accès physique maîtrisé** : boîtiers et supports scellés, photographiés chaque mois ; la version, le schéma et les
  extensions de chaque nœud du cluster sont comparés chaque nuit à git ; un nœud qui a subi un accès physique imprévu est
  réinstallé.
- **Wazuh** : agents sur tous les hôtes, VM et VPS, intégrité des fichiers sensibles, vulnérabilités, corrélation.
  Commandes à distance et réponse active coupées ; l'API du SIEM n'est pas joignable par les agents.
- **Comptes de service à commande forcée** : là où un flux passe par SSH, la clé ne peut lancer qu'un seul script
  (`restrict`, `from=`, `command=`).
- **Conteneurs hors cluster avec Podman sans root**, en lecture seule, n'acceptant que les images doublement signées.

## Les postes

- **Le poste de développement n'a ni clé ni jeton de production.** Les dépendances s'installent sans exécuter leurs
  scripts, et une nouvelle version attend quelques jours avant d'être prise.
- **Le poste de signature** ne fait que relire et signer : il ne joint pas Teleport, il est éteint hors usage.
- **Les comptes qui comptent** (DNS, hébergeurs) sont protégés par clé matérielle ; le DNS limite l'émission de
  certificats à un seul compte et une seule méthode (CAA).

## Identité des clients

Les applications destinées aux clients ne gèrent pas elles-mêmes les mots de passe : elles s'appuient sur un
**fournisseur d'identité unique** (Authentik), sur le portail.

- **Clés d'accès (passkeys)** : liées au vrai domaine, elles résistent à l'hameçonnage classique.
- **Chaque application vérifie elle-même le jeton** : signature, algorithme, émetteur et destinataire. Elle ne fait
  jamais confiance à un en-tête injecté par le proxy.
- **Correctifs critiques sous 48 h**, et une console d'administration joignable seulement à travers Teleport.

## Secrets

- **Chiffrés dans git avec SOPS et age** : une clé par VM, une pour le cluster, et la clé de l'administrateur en secours.
  Rien n'est en clair dans un dépôt ; un crochet refuse tout commit qui contiendrait un secret en clair.
- **Vaultwarden** pour les mots de passe des humains, dans le cœur.
- **Un détenteur par secret** : chaque jeton n'existe que là où il sert.
- **Jamais de secret en argument de commande ni dans un journal** : saisie masquée, passage par l'entrée standard ou
  par fichier.
- **Les clés privées ne quittent jamais leur machine.**

## Leurres

Des **jetons pièges** sont posés là où un intrus chercherait : une fausse entrée dans le coffre de mots de passe, une
fausse clé SSH sur le poste de développement, un faux jeton sur la forge de développement, et des fichiers-pièges sur
les machines exposées. Personne n'a de raison légitime d'y toucher : toute utilisation sonne en urgence (voir
[supervision](10-supervision.md)).

## La limite assumée de Kata

Un outil de sécurité basé sur eBPF ne voit pas à l'intérieur des micro-VM : les sites dynamiques exécutent leurs appels
système dans leur propre noyau. Pour eux, la détection passe par les politiques réseau, les journaux applicatifs et
l'audit des bases. C'est le prix d'une frontière dure, et il est choisi.
