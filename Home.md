# Accueil

Bienvenue sur le Wiki du projet **PFEE-Munic-2025** !

Ce projet, désormais finalisé, a été conçu pour traiter et analyser des signaux via une chaîne de traitement complète. Ce Wiki documente non seulement l'installation, l'utilisation et la configuration du système, mais détaille également l'architecture du code et le rôle de chacun de ses modules.

## Table des matières

- [Installation](Installation)
- [Utilisation](Utilisation)
- [Configuration](Configuration)
- [Architecture du Code](Architecture-du-Code)

---

## Aperçu du Projet

Le projet **PFEE-Munic-2025** se compose de plusieurs modules complémentaires qui collaborent pour transformer des données brutes en informations exploitables. Voici un aperçu des principales parties :

### 1. Signal Processing

Ce module, situé dans le dossier **signal_processing**, est au cœur du traitement des signaux et inclut :
- **Génération de Données** : Simulation de la collecte de données (par exemple, émulation de mesures issues de capteurs) pour alimenter le système.
- **Calibration** : Ajustement des données brutes à l’aide de coefficients et de transformations pour corriger les écarts et améliorer la précision.
- **Débruitage** : Application de filtres (passe-bas, passe-haut, etc.) pour éliminer le bruit et isoler le signal utile.

### 2. Classifier

Le module **classifier** regroupe les algorithmes de classification. Après traitement par le module de signal processing, il analyse les données pour déterminer des catégories ou états spécifiques.

### 3. Simulator

Le dossier **simulator** contient le code permettant de simuler la chaîne complète du système. Ce module permet de tester l'intégration des différentes étapes (génération, traitement, classification) dans un environnement contrôlé.

### 4. CLI (Command-Line Interface)

Le dossier **cli** ainsi que le script **pfee_cli.py** constituent l'interface en ligne de commande du projet. Ils permettent d'exécuter les différentes étapes du traitement en lançant les modules correspondants (signal processing, classification, simulation) et offrent une interface pratique pour tester ou automatiser le pipeline.

### 5. Fichiers de Configuration et Tests

- **testo.json** : Fichier de configuration ou de test utilisé pour paramétrer ou valider certaines fonctionnalités du projet.

---

Ce Wiki vous guidera à travers :

- **L'installation** pour préparer votre environnement.
- **L'utilisation** pour lancer et exploiter les fonctionnalités principales.
- **La configuration** pour adapter les paramètres selon vos besoins.
- **L'architecture du Code** qui détaille le rôle et l'interaction des différents modules.

Explorez les sections pour en savoir plus sur chaque aspect du projet et comprendre comment les différents modules s'articulent pour former un système cohérent et performant.

Bonne navigation !
