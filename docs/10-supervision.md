# Supervision

[← Sommaire](../README.md)

Cinq couches, toutes centralisées sur la plateforme, et une règle : **une alerte = une action à faire**, avec son
runbook en lien. Une alerte qui ne demande rien est supprimée.

| Couche | Outils | Ce qu'elle voit |
|---|---|---|
| Métriques | VictoriaMetrics, vmalert, Alertmanager | santé des machines et des conteneurs, hyperviseurs, sondes externes, consommation électrique, mises à jour, dérive |
| Journaux | Loki, Grafana Alloy | journaux de toutes les machines et de tous les conteneurs |
| SIEM | Wazuh | intégrité des fichiers, vulnérabilités du système, règles d'attaque, corrélation |
| Réseau | Suricata, CrowdSec | attaques sur le fil, bannissements partagés |
| Applications | WAF, journaux des sites | ce qui se passe dans les micro-VM, que l'hôte ne voit pas |

```mermaid
flowchart LR
    subgraph M["Sur les machines"]
        NE["exporters"]
        AL["Alloy"]
        AW["agent Wazuh"]
        AC["agent CrowdSec"]
    end
    subgraph PLAT["Plateforme"]
        VM["VictoriaMetrics<br/>vmalert"]
        LK["Loki"]
        WZ["Wazuh"]
        AM["Alertmanager"]
        GF["Grafana"]
    end
    FW{{"Pare-feu central<br/>API CrowdSec, Suricata"}}
    IA["IA d'exploitation"]
    YOU(["Administrateur<br/>mail et ntfy"])

    VM -- "relève" --> NE
    AL --> LK
    AW --> WZ
    AC -- "signalements" --> FW
    VM --> AM
    WZ --> AM
    AM == "critiques, en direct" ==> YOU
    AM -- "le reste" --> IA -- "digest" --> YOU
    GF -- "requêtes" --> VM
    GF -- "requêtes" --> LK
```

## Les métriques

- **VictoriaMetrics**, compatible Prometheus et bien plus sobre en mémoire. Les cibles sont rangées dans le dépôt
  infra, une par machine.
- **Exporters sur toutes les machines**, hyperviseurs et pare-feu compris, plus l'état des hyperviseurs, des mises à
  jour, des tunnels Teleport et des agents de sécurité.
- **Les watts mesurés** : des prises pilotables en local, sans cloud, remontent la consommation de chaque machine.

## Les journaux

Alloy collecte les journaux de toutes les machines et de tous les conteneurs vers Loki, consultables dans Grafana à
côté des métriques. Les journaux d'audit de Teleport et les refus du pare-feu y arrivent aussi.

## Wazuh

- **Intégrité des fichiers sensibles en temps réel** : le contenu des fichiers n'est pas recopié dans les alertes,
  puisque certains contiennent des clés.
- **Détection des vulnérabilités** : les paquets de chaque machine sont comparés aux bases de CVE.
- **Corrélation** : règles d'attaque, refus inattendus du pare-feu, fichiers-pièges lus.
- **Un composant qui voit tout, donc bridé** : commandes à distance coupées sur les agents, réponse active désactivée
  hors façade.

## Alertes

- **Chaque règle porte un lien vers son runbook**, dans le dépôt infra.
- **Les alertes critiques partent en direct** vers l'administrateur (mail et ntfy auto-hébergé) **et** vers l'IA
  d'exploitation. L'IA ne retarde jamais une critique, et ne peut pas la faire taire.
- **Les autres passent par l'IA**, qui les regroupe et les résume en digest (voir
  [IA d'exploitation](12-ia-exploitation.md)).
- **Des réparations choisies d'avance** : une alerte précise déclenche une réparation écrite à l'avance, sans risque,
  limitée en nombre et journalisée. Un service planté est relancé trois fois au plus, puis on alerte ; une sauvegarde
  ratée est retentée une fois ; un disque trop rempli voit ses caches et ses vieilles images nettoyés.

| Famille | Exemples |
|---|---|
| Disponibilité | site injoignable de l'extérieur, machine injoignable, signal de vie manquant |
| Accès | machine plus joignable par Teleport, redémarrage qui la rendrait injoignable |
| Intrusion | fichier-piège lu, flux refusé inattendu, volume sortant anormal |
| Chaîne d'approvisionnement | image sans signature valide, vulnérabilité critique dans une image en service |
| Mises à jour | correctifs en attente trop longtemps, retour arrière, porte de santé rouge |
| Dérive | écart entre le réel et le déclaré |
| Sauvegardes | sauvegarde ou exercice de restauration en échec |

## Les tableaux de bord

Grafana porte les **tableaux d'objectifs** : disponibilité et latence des sites, taux d'erreur, état des anneaux,
dérive, watts, et une ligne par promesse du [tableau des preuves](13-resilience.md#les-preuves).

## La supervision externe

Toute la supervision vit à la maison : si la maison perd le courant ou internet, plus rien n'alerte. Une sonde tourne
donc **ailleurs**, sur le second VPS, chez l'autre hébergeur, avec un seul outil et **aucun accès entrant** vers l'infra.

```mermaid
flowchart LR
    subgraph EXT["Second VPS"]
        PROBE["Sonde externe"]
    end
    SITES(["Sites et entrée<br/>vus d'internet"])
    AM["Alertmanager<br/>à la maison"]
    BAK["Dernière sauvegarde<br/>réussie"]
    YOU(["Administrateur"])
    SITE2["Second site"]

    PROBE -- "HTTPS" --> SITES
    AM -. "signal de vie<br/>chaque minute" .-> PROBE
    BAK -. "signal de vie" .-> PROBE
    PROBE == "si un signal s'arrête,<br/>par un canal hors maison" ==> YOU
    SITE2 -- "surveille" --> PROBE
```

- **Elle teste les sites et l'entrée depuis internet**, et mesure la disponibilité réellement observée.
- **Elle attend deux signaux de vie** : celui d'Alertmanager, et celui de la dernière sauvegarde réussie. Si l'un
  s'arrête, c'est elle qui prévient, par un canal qui ne passe pas par la maison.
- **Le second site surveille la sonde** à son tour.
