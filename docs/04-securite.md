# Sécurité

[← Sommaire](../README.md)

Face à des attaquants outillés qui sondent tout pour pas cher, l'architecture ne compte sur aucune obscurité :
**surface minimale, frontières dures, détection rapide**. Chaque étape d'une attaque rencontre au moins deux parades
indépendantes : si l'une cède, l'autre tient.

## L'isolation suit l'exposition

```mermaid
flowchart TB
    subgraph A["Façade · le plus exposé"]
        direction LR
        K1["site client<br/>micro-VM, son propre noyau"]
        K2["site client<br/>micro-VM, son propre noyau"]
        KH["VM hôte Kata"]
        K1 --- KH
        K2 --- KH
    end
    subgraph B["Cœur · les joyaux"]
        direction LR
        V1["VM identité"]
        V2["VM secrets"]
        V3["VM forge"]
        V4["VM bases"]
    end
    subgraph C["Plateforme · l'interne"]
        direction LR
        W["VM SIEM"]
        O["VM observation"]
        AP["VM applis<br/>conteneurs durcis"]
    end
```

- **Façade : Kata Containers.** Chaque site client tourne dans sa micro-VM (Cloud Hypervisor) avec son propre noyau,
  dans une VM hôte avec virtualisation imbriquée. Un site compromis ne voit ni ses voisins ni l'hôte. Le reverse proxy
  vit dans une VM séparée.
- **Cœur : une VM par service sensible.** Identité, secrets, forge et bases ont chacun leur noyau et leur pare-feu
  local.
- **Plateforme : des VM seulement.** Les petits services en conteneurs vivent dans une VM « applis » : un conteneur qui
  s'échappe tombe dans cette VM, pas sur l'hôte qui porte le SIEM et les journaux.
- **Aucun conteneur sur un hyperviseur.**

## Clients cloisonnés entre eux

- **Aucun trafic d'une micro-VM cliente vers une autre** : seul le reverse proxy les joint.
- **Limites par client** de processeur, de mémoire et de disque : un client attaqué ou surchargé ne gêne pas les autres.
- **Restauration par site**, sans toucher aux autres.
- **Prouvé à chaque changement réseau** : un test automatique fait tenter au site A de joindre le site B, et le
  déploiement échoue si ça passe.

## Défense en profondeur

| Étape d'attaque | Ce que tente l'attaquant | Parades |
|---|---|---|
| Accès initial | exploiter un site ou un service exposé | une seule entrée, WAF Coraza, CrowdSec, Suricata, passkeys, images scannées |
| Exécution | lancer du code dans un conteneur | Kata sur la façade, conteneurs en lecture seule sans capacités |
| Persistance | s'installer durablement | dérive détectée chaque nuit, nœuds élastiques remis à zéro, seuls les commits signés s'appliquent |
| Élévation de privilèges | passer root, sortir du conteneur | noyau invité Kata, correctifs de sécurité en continu, `no-new-privileges` |
| Évasion vers l'hôte | sortir de la VM vers l'hyperviseur | deux hyperviseurs à traverser pour un site client, correctifs QEMU et KVM en express |
| Mouvement latéral | rebondir vers le cœur | zones en refus par défaut, hôtes autonomes sans clé partagée, gestion seulement depuis Teleport, mTLS |
| Vol d'identifiants | récupérer des secrets | secrets dynamiques, certificats de quelques jours, aucun mot de passe statique |
| Exfiltration | sortir des données | proxy de sortie en liste blanche, DNS filtré, alerte de volume sortant |
| Impact | chiffrer, effacer | sauvegardes sans droit d'effacement, copie hors site tirée, copie hors ligne, restauration testée chaque semaine |
| Manipulation de l'IA | tromper l'IA d'exploitation par les journaux | aucune action possible, plancher de gravité, alertes critiques en direct |

### Compter les failles

Pour aller d'internet jusqu'au cœur, un attaquant doit enchaîner :

- **par un site client, cinq à six failles** : l'application, le noyau de la micro-VM, Cloud Hypervisor, la VM hôte
  Kata, QEMU sur l'hôte de la façade, puis l'identité ou la forge, les seuls services du cœur que la façade peut
  joindre ;
- **par le reverse proxy, quatre** : l'application, le noyau de sa VM, QEMU, puis un service du cœur ;
- **par une application interne, quatre aussi**, après avoir passé l'authentification.

Avec un cluster entre les étages, chaque chemin s'arrêterait à l'évasion vers l'hôte : root sur la façade donnerait
directement le cœur. C'est pour ça qu'il n'y en a pas (voir [architecture](01-architecture.md#pourquoi-pas-de-cluster)).

## Hôtes

- **Chiffrement intégral** : LUKS2 sur chaque machine, déverrouillé au démarrage par la puce TPM 2.0 (Clevis, lié à
  l'état de Secure Boot). Les redémarrages de nuit ne bloquent pas sur une invite de mot de passe, et un disque volé
  reste illisible.
- **Firmware d'abord** : mot de passe du BIOS, Secure Boot, gestion à distance du constructeur et démarrage réseau
  coupés, réveil réseau seulement sur les nœuds élastiques.
- **Pare-feu local** sur chaque hôte, en plus du pare-feu central.
- **Wazuh** : agents sur les machines, intégrité des fichiers sensibles en temps réel, vulnérabilités, corrélation.
  Commandes à distance et réponse active coupées sur les agents hors façade.
- **Comptes de service à commande forcée** : là où un flux passe par SSH, la clé ne peut lancer qu'un seul script
  (`restrict`, `from=`, `command=`), avec `sudo` limité à ce script.
- **Hôtes réduits à l'essentiel** : résolution de noms multicast coupée, réglages noyau de durcissement réseau,
  connexion SSH par clé seulement, aucune sortie internet hors du proxy de sortie.

## Conteneurs et services

Partout dans les conteneurs :

- utilisateur non root dès le démarrage ;
- `cap_drop: ALL`, `no-new-privileges`, et seulement le strict nécessaire en retour ;
- système de fichiers en lecture seule, `tmpfs` en `mode=1777` pour ce qui doit être écrit ;
- **un profil seccomp propre à chaque famille de runtime** : un profil prévu pour nginx, réutilisé pour un binaire Go,
  bloquait `getpeername` et cassait l'envoi de mails ;
- limites de mémoire et de processus ;
- **adresse IP fixe** dès qu'une règle de pare-feu en dépend ;
- images maison durcies, bases minimales sans shell pour les nouvelles.

Les services installés nativement suivent la même idée avec systemd : compte dédié, `NoNewPrivileges`, système en
lecture seule sauf les données (`ProtectSystem=strict`), `/tmp` privé.

## Identité des clients

Les applications destinées aux clients ne gèrent pas elles-mêmes les mots de passe : elles s'appuient sur un
**fournisseur d'identité unique** (Authentik), dont la configuration est versionnée dans git (blueprints).

- **Clés d'accès (passkeys)** : l'authentification repose sur WebAuthn, lié au vrai domaine. Une fausse page de
  connexion ne peut pas rejouer une clé d'accès : l'hameçonnage classique ne prend pas.
- **Session liée au réseau du client** : le cookie de session est attaché à l'opérateur d'origine. Rejoué depuis un
  autre fournisseur d'accès, il est refusé.
- **Chaque application vérifie elle-même le jeton** : signature, algorithmes, émetteur et destinataire. Elle ne fait
  jamais confiance à un en-tête injecté par le proxy.
- **Fournisseur hors de portée** : il vit dans le cœur, jamais sur la façade ; sa console d'administration n'est
  joignable qu'à travers Teleport. CrowdSec lit ses journaux.

## Secrets

**OpenBao** est le coffre à secrets, dans le cœur :

- **Secrets dynamiques** : les identifiants de base de données sont créés à la demande et expirent. Plus aucun mot de
  passe de base statique.
- **PKI interne** : certificats de quelques jours pour le TLS mutuel entre services (voir [certificats](08-certificats.md)).
- **Transit** : la clé de signature des images ne sort jamais du coffre (voir [CI/CD](06-ci-cd.md)).
- **Accès** : les humains par le fournisseur d'identité, les machines par des secrets à usage unique.
- **Déverrouillage manuel** après un redémarrage, clés réparties : c'est le seul composant qui ne redémarre pas seul.

Et toujours :

- **Un détenteur par secret** : chaque jeton n'existe que là où il sert.
- **Jamais de secret en argument de commande ni dans un journal** : saisie masquée, passage par l'entrée standard ou
  par fichier.
- **Les clés privées ne quittent jamais leur machine.**

## Leurres

Des **fichiers-pièges** (faux identifiants, fausse sauvegarde, fausse clé) sont posés sur les machines exposées. Ils ne
servent qu'à être surveillés : toute lecture déclenche une alerte, avec le programme et le compte qui l'a ouverte.
C'est un signal d'intrusion à très faible bruit : personne n'a de raison légitime d'y toucher (voir
[supervision](10-supervision.md)).

## La limite assumée de Kata

Un outil de sécurité runtime basé sur eBPF ne voit pas à l'intérieur des micro-VM : les sites clients exécutent leurs
appels système dans leur propre noyau, invisible depuis l'hôte. Sur la façade, la détection passe donc par le WAF,
Suricata, CrowdSec et les journaux des sites. C'est le prix d'une frontière dure, et il est choisi.
