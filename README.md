# LynxEye

**LynxEye** est une application web fullstack en cours de développement, inspirée de façon simplifiée par le fonctionnement de *Darktrace*. L'objectif du projet est de proposer une interface légère permettant de surveiller le trafic réseau et de repérer des comportements inhabituels ou des anomalies basiques.

> **Statut du projet :** En cours de développement (prototype / MVP).

## Objectifs et fonctionnalités prévues

* **Tableau de bord réseau** : Affichage des connexions actives, des volumes de données échangés et des principaux protocoles.
* **Détection simple d'anomalies** : Repérage d'événements sortant de l'ordinaire par rapport à un comportement de référence (ex. : pic de trafic soudain, scans de ports simples, connexions vers des adresses inhabituelles).
* **Système d'alertes** : Liste des événements jugés suspects avec un indicateur de gravité basique.
* **Historique des logs** : Consultation et filtrage simple des événements enregistrés.

## Structure du projet

> *À adapter selon l'organisation réelle de votre dépôt.*

```text
LynxEye/
├── frontend/       # Interface web (visualisation des données et des alertes)
├── backend/        # API et traitement des données réseau
└── README.md
```
