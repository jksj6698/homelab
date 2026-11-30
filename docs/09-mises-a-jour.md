# Mises à jour

[← Sommaire](../README.md)

**Tout l'état voulu de l'infra vit dans git, et les machines le tirent elles-mêmes.** Une mise à jour, c'est un commit
relu et signé ; personne ne pousse sur une machine, et aucun automate ne détient les clés de tout.

## Une façon de déployer par couche

| Couche | Outil | Ce qu'elle décrit |
|---|---|---|
| Cluster | Flux, en mode étiquette signée | tout ce qui tourne dans le cluster, politiques comprises |
| VM | tirage signé, puis Ansible en local | la configuration et les conteneurs de chaque VM |
| Cycle de vie des VM | OpenTofu, dans le runner de confiance | création des VM, dans un pool limité |
| Niveau 0 | à la main, selon une fiche | pare-feu, coffre, Teleport, runner de confiance |

Les hyperviseurs s'installent à la main, une fois. Tout le reste vient de git : **une machine qu'on ne sait pas
reconstruire n'a pas sa place**.

## Le tirage signé sur les VM

```mermaid
sequenceDiagram
    participant T as Minuteur de la VM
    participant M as Miroir git
    participant N as VM
    participant V as VPS 2
    T->>M: récupère le dépôt (lecture seule)
    N->>N: vérifie la signature de l'étiquette (deux clés matérielles admises)
    N->>N: numéro plus haut que le précédent ? étiquette non expirée ?
    N->>N: vérifie le commit et sa filiation
    alt tout est valide
        N->>N: Ansible en local, sur un arbre propre
    else un contrôle échoue
        N->>N: n'applique rien, alerte
    end
    N->>V: rapport signé
```

- **Un petit outil maison**, d'environ cent cinquante lignes, versionné et testé, fait ce travail sur chaque VM.
- **Compromettre la forge ou le miroir ne suffit pas** : il faudrait aussi une clé matérielle, qui n'y est pas.
- **Anti-retour** : une étiquette dont le numéro n'est pas plus haut que celui de la dernière appliquée est refusée et
  signalée.

## Le cluster

- **Flux ne suit que les étiquettes dont l'étiquette et le commit sont signés** par les clés de l'administrateur. Une
  étiquette non signée, ou signée par une autre clé, est ignorée : la dernière version valide reste appliquée.
- **Les contrôleurs de Flux sont bridés** : pas de référence vers un autre espace de noms, pas de source distante,
  compte de service obligatoire.
- **Deux suites d'étiquettes** : les sites, appliqués avec un compte limité à leurs espaces de noms, et l'infra
  (politiques, droits, réseau), signée dans une séance à part.
- **Les étiquettes sont protégées dans la forge**, et la supervision compare chaque révision appliquée à la plus
  haute déjà vue : un retour en arrière, ou un ancien commit présenté sous un nouveau numéro, sonne.
- **Talos et Kubernetes se mettent à jour nœud par nœud**, le matin : un nœud, un jour d'attente, puis les autres. Les
  régressions du firmware des Raspberry Pi se voient ainsi sur un seul nœud.

## Les anneaux

```mermaid
flowchart LR
    A0["<b>Anneau 0</b><br/>tout de suite"]
    A1["<b>Anneau 1</b><br/>après un jour"]
    A2["<b>Anneau 2</b><br/>après trois jours"]
    GEL["<b>Gel</b><br/>une commande<br/>suspend tout"]
    A0 --> A1 --> A2
```

- **Une version passe d'anneau en anneau** si rien n'a sonné pendant l'attente.
- **Le gel** suspend tous les déploiements en une commande, par exemple pendant une absence ou un incident.
- **Le niveau 0 n'est dans aucun anneau** : il se met à jour à la main, en fenêtre annoncée.

## La sécurité en express

Les correctifs de sécurité du système passent **hors anneaux**. Teleport et le fournisseur d'identité des clients
reçoivent leurs correctifs critiques **sous 48 h**. Toutes les images sont reconstruites régulièrement, et tout de
suite pour une vulnérabilité critique.

## Ne jamais redémarrer à l'aveugle

- **Vérification Teleport avant redémarrage** : le service démarre avec la machine, le nom du bastion se résout à la
  bonne adresse, et cloud-init ne réécrira pas le fichier `hosts`. Ce sont trois causes réelles de machines devenues
  injoignables après un redémarrage.
- **Redémarrage seulement si un nouveau noyau l'exige** ; sinon, seuls les services touchés sont relancés.
- **Ordre de reprise après coupure de courant** fixé et essayé : pare-feu, switchs, coffre, Teleport, registre, cœur,
  exploitation, nœuds du cluster, portail, machine élastique.

## La dérive

Chaque nuit, Ansible compare le réel au déclaré en simulation, et le résultat part au SIEM. **Un écart devient une
alerte** : une correction faite à la main est une dérive, à reporter dans git ou à annuler. Le second VPS compare en
plus la version appliquée par chaque hôte et par le cluster à la dernière étiquette signée.

## Le budget d'entretien

L'entretien a un budget : **environ une heure par jour ouvré**, compté brique par brique en minutes par mois et mesuré
chaque semaine. S'il dépasse deux mois de suite, des coupes sont prévues d'avance, dans un ordre fixé ; aucune brique
nouvelle n'entre tant que le total dépasse le budget.
