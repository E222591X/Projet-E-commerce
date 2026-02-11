# E-POKECARD - Boutique E-Commerce (SAE 3.01)

Bienvenue sur le dépôt de **E-POKECARD**, une application web e-commerce complète développée avec le framework **CodeIgniter 4**. Ce projet a été conçu pour répondre à des problématiques de gestion de catalogue, de paniers et de commandes dans un environnement industrialisé via **Docker**.

##  Stack Technique
- **Backend :** PHP 8.4.12 (Framework CodeIgniter 4)
- **Frontend :** HTML5, CSS3
- **Base de données :** MySQL
- **Infrastructure :** Docker / Podman (Conteneurisation complète)

##  Guide de Lancement Rapide

### 1. Récupération du projet
```bash
git clone https://github.com/E222591X/Projet-E-commerce.git projet
cd projet

```

### 2. Démarrage Automatisé

Le projet est entièrement automatisé via des scripts shell pour simplifier le déploiement.

**Sur Linux / Mac :**

```bash
chmod +x scripts/run_container.sh
./scripts/run_container.sh

```

**Sur Windows (Docker Desktop) :**
Utilisez PowerShell :

```powershell
.\scripts\Windows\run_container.sh

```

---

##  Points clés du projet

* **Architecture MVC :** Séparation stricte de la logique métier, des données et de l'interface.
* **Gestion de la donnée :** Implémentation d'un schéma relationnel SQL robuste.
* **DevOps :** Automatisation de l'environnement de développement avec Docker.
* **Autonomie :** Gestion du multilingue et des permissions d'accès.

##  Équipe & Rôle

Projet réalisé en équipe de 4. Mon rôle s'est concentré sur :

- Le developpement des vues pour les page de paiement et page d'accueil
- Le developpement des scripts pour automatiser le deploiement
- Le developpement des controlleur pour la gestion de produit,gestion paiement
- Le developpement des design pattern comme builder pattern,factory pattern (pour la creation d'un compte) et strategy pattern (pour la gestion de paiement)

