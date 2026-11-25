# Mises à jour

[← Sommaire](../README.md)

**Tout l'état voulu de l'infra vit dans un dépôt git, et les machines le tirent elles-mêmes.** Une mise à jour, c'est un
commit ; la promouvoir d'un anneau à l'autre, c'est déplacer une étiquette git signée. Rien n'est poussé sur une
machine, et personne ne détient les clés de tout.

## Le dépôt infra

| Couche | Outil | Ce qu'elle décrit |
|---|---|---|
| Machines | OpenTofu | VM et conteneurs Proxmox, politiques du coffre à secrets, une part du pare-feu |
| Configuration | Ansible | un rôle par étage |
| Services | fichiers compose | les conteneurs de chaque VM |
| Exploitation | fichiers versionnés | règles d'alerte, tableaux Grafana, règles Wazuh, configuration du fournisseur d'identité |

Proxmox s'installe à la main, une fois. Tout le reste vient de git : **une machine qu'on ne sait pas reconstruire n'a
pas sa place**.

## La réconciliation, en tirage

```mermaid
sequenceDiagram
    participant T as Minuteur du nœud
    participant G as Forge
    participant N as Nœud
    T->>G: récupère le dépôt (lecture seule)
    G-->>N: étiquette de son anneau
    N->>N: git verify-tag
    alt signature valide
        N->>N: ansible-pull, puis docker compose up
        N->>N: images : cosign verify
    else signature absente ou invalide
        N->>N: n'applique rien, alerte
    end
```

Compromettre la forge ne suffit pas : il faudrait aussi la clé de signature, qui n'y est pas.

## Les anneaux

Un anneau n'est pas un jour de la semaine : c'est **une étiquette signée** que chaque nœud suit. Une version passe à
l'anneau suivant quand ses portes de santé sont restées vertes pendant le temps de trempage.

```mermaid
flowchart LR
    A1["<b>Anneau 1 · canari</b><br/>poste de développement,<br/>plateforme<br/>trempage : 1 jour"]
    A2["<b>Anneau 2</b><br/>registre, cœur hors coffre à secrets,<br/>runners<br/>trempage : 3 jours"]
    A3["<b>Anneau 3</b><br/>façade, puis les Pi Teleport<br/>l'un après l'autre"]
    MAN["<b>À part</b><br/>coffre de sauvegarde,<br/>coffre à secrets<br/>fenêtre manuelle"]
    A1 -- "portes vertes" --> A2 -- "portes vertes,<br/>un clic" --> A3
```

- **Portes de santé** : sondes externes vertes, taux d'erreur stable, aucun retour arrière de conteneur, aucune alerte
  critique pendant le trempage. Le contrôle est automatique ; la promotion vers l'anneau le plus exposé reste un clic.
- **Une porte rouge fait reculer l'étiquette** : les nœuds de l'anneau reviennent seuls à la version précédente.
- **Les trois membres d'etcd ne redémarrent jamais la même nuit.**
- **Le coffre à secrets** redémarre dans une fenêtre surveillée, puisqu'il attend un déverrouillage humain.

## La sécurité en express

Les correctifs de sécurité du système passent **partout, plusieurs fois par jour, hors anneaux**. Une faille critique
sur une machine exposée (note élevée, exploitée activement) déclenche une mise à jour immédiate. Les correctifs QEMU et
KVM suivent la même voie : ce sont eux qui tiennent les frontières de VM.

## Ne jamais redémarrer à l'aveugle

```mermaid
flowchart TB
    S["passage de nuit"] --> P{"frein à main<br/>ou étiquette de gel ?"}
    P -- oui --> X["rien"]
    P -- non --> N{"redémarrage<br/>nécessaire ?"}
    N -- non --> Z["rien"]
    N -- oui --> T{"la machine restera-t-elle<br/>joignable par Teleport ?"}
    T -- non --> AL["annule et alerte"]
    T -- oui --> K{"nouveau noyau<br/>en attente ?"}
    K -- oui --> R["redémarre la machine<br/>disque déverrouillé par la puce TPM"]
    K -- non --> SV["relance seulement<br/>les services touchés"]
```

- **Vérification Teleport** : le service démarre avec la machine, le nom du bastion se résout à la bonne adresse, et
  cloud-init ne réécrira pas le fichier `hosts`. Ce sont trois causes réelles de machines devenues injoignables après un
  redémarrage.
- **Frein à main et étiquette de gel** : un interrupteur central suspend tous les passages, une étiquette bloque toute
  promotion.
- **Redémarrages échelonnés par anneau** : la supervision est revenue quand les autres redémarrent, et la façade ne tombe
  pas en même temps que tout le reste.

## Images de conteneurs

- **Un catalogue des versions autorisées**, tenu à jour automatiquement : il n'accepte qu'un correctif de la même
  branche, jamais une préversion ni un changement de version majeure.
- **Les versions majeures ne partent pas seules** : leurs notes de version sont lues et résumées par l'IA d'exploitation,
  qui signale ce qui casse ; la décision reste humaine (voir [IA d'exploitation](12-ia-exploitation.md)).
- **Côté machines**, au rythme de leur anneau : la nouvelle version est appliquée, les réponses des services sont
  comparées avant et après, et **la version précédente revient seule** si quelque chose ne répond plus. Une version qui
  a échoué est bloquée sur cette machine et signalée.

## La dérive

Chaque nuit, `tofu plan` et `ansible --check` comparent le réel au déclaré. **Un écart devient une alerte** : une
correction faite à la main en production est une dérive, à reporter dans git ou à annuler.

## Le budget de temps

L'objectif d'exploitation est chiffré : **moins de deux heures d'entretien par mois**. Trois mois au-dessus, on retire
une brique. L'audit de Teleport mesure le temps passé sur chaque machine, et dit quelle brique coûte trop.
