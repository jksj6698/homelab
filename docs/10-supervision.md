# Supervision

[← Sommaire](../README.md)

Une règle : **une alerte = une action à faire**, avec sa fiche. Une alerte qui ne demande rien est supprimée. Et les
alertes **sortent de la maison** : si la maison tombe, quelqu'un le sait quand même.

| Couche | Outils | Ce qu'elle voit |
|---|---|---|
| Métriques | Prometheus, Alertmanager, Grafana | santé des machines, du cluster, de Flux, des sauvegardes, des certificats |
| SIEM | Wazuh | intégrité des fichiers, vulnérabilités, règles d'attaque, corrélation, événements de Teleport |
| Cluster | Falco, audit de l'API Kubernetes, refus de Cilium | exécutions suspectes, lecture de secrets, changements de droits, sorties refusées |
| Réseau | Suricata, CrowdSec | attaques sur le fil, bannissements |
| Externe | sondes du second VPS | ce que voit un visiteur, et le silence de la maison |

```mermaid
flowchart LR
    subgraph M["Machines et cluster"]
        NE["exporters"]
        AW["agents Wazuh"]
        FA["Falco, audit Kubernetes"]
    end
    subgraph OPS["Exploitation"]
        PR["Prometheus"]
        WZ["Wazuh"]
        COL["Collecteur<br/>journaux du cluster"]
        AM["Alertmanager"]
        ACT["Actions sûres"]
    end
    subgraph V2["VPS 2"]
        NT["ntfy"]
        PROBE["Sondes externes,<br/>signal de vie"]
    end
    YOU(["Administrateur"])
    IA["IA d'exploitation<br/>copie, sens unique"]

    PR -- "relève" --> NE
    AW --> WZ
    FA --> COL --> WZ
    PR --> AM
    WZ --> AM
    AM == "urgent, de jour" ==> NT ==> YOU
    AM -- "alertes choisies" --> ACT
    AM -. "copie" .-> IA
    PROBE == "si la maison se tait" ==> NT
```

## Trois niveaux d'alerte

| Niveau | Quand | Exemples |
|---|---|---|
| Urgent, avec sonnerie | tout de suite, jour et nuit | site coupé, signal de vie perdu, jeton piège utilisé, Falco critique, signature refusée, écart de version |
| De jour | dans la journée | sauvegarde ratée, disque qui se remplit, certificat proche de l'échéance, nœud perdu |
| Rapport du matin | lu au calme | tout le reste |

- **Chaque alerte renvoie à sa fiche** : symptôme, cause, correction, et qui a le droit d'agir.
- **Des événements de test sonnent régulièrement**, pour prouver que la chaîne d'alerte marche de bout en bout.
- **Les métriques trop bavardes sont coupées** à la source, et le SIEM a son plafond de mémoire avec une alerte avant.

## Les actions sûres

Quelques réparations, écrites à l'avance, sont lancées par une alerte précise :

1. redémarrer un service en échec ;
2. relancer le tirage signé sur un hôte en dérive ;
3. relancer une sauvegarde ratée ;
4. vider les journaux tournés d'un disque plein ;
5. redémarrer un déploiement en échec dans le cluster ;
6. suspendre Flux pour un site dont le déploiement échoue ;
7. geler les déploiements si une vérification échoue ;
8. relancer la synchronisation de la copie statique.

Garde-fous : chaque action est écrite, réversible et essayée régulièrement ; un plafond par heure, trois essais puis
une alerte ; **jamais sur le niveau 0**, jamais d'effacement ni de bascule de base ; jamais déclenchée par l'IA ; une
identité machine courte, et une trace de chaque action dans le SIEM.

## Le niveau 0 sous surveillance

Les événements de Teleport (session de niveau 0, nouvel utilisateur, rôle, jeton, appareil de double authentification)
et la comparaison nocturne de la configuration du pare-feu, du coffre et de Teleport sonnent sur le téléphone. Les
postes d'administration et de signature ont eux aussi leur agent Wazuh.

## La surveillance externe

Toute la supervision interne vit à la maison : si la maison perd le courant ou internet, plus rien n'alerte de
l'intérieur. Le **second VPS**, chez un autre hébergeur, surveille donc de l'extérieur, sans aucun accès entrant vers
la maison :

- **un signal de vie** de l'exploitation, qui sonne au bout de quelques minutes de silence ;
- **des sondes HTTP** sur les sites, comme un visiteur ;
- **l'empreinte des pages et des certificats**, pour voir une défiguration ou un certificat changé ;
- **les journaux de transparence des certificats**, pour voir un certificat émis ailleurs ;
- **la fraîcheur des versions** : chaque hôte et le cluster doivent appliquer la dernière étiquette signée.
