# CoLive - Guide de Développement

Bienvenue sur le projet **CoLive**. Ce guide contient toutes les instructions pour configurer ton environnement, régénérer la base de données avec des données réalistes et lancer les tests.

---

## 1. Installation du projet

1.  **Cloner le projet** et installer les dépendances PHP via Composer :
    ```bash
    composer install
    ```

2.  **Configuration des bases de données** :
    Créez ou modifiez vos fichiers `.env.local` (pour le développement) et `.env.test.local` (pour les tests) avec vos accès MySQL :
    ```env
    # Exemple de configuration
    DATABASE_URL="mysql://afan0006:afan0006@mysql:3306/afan0006_colive?serverVersion=10.11.2-MariaDB&charset=utf8mb4"
    ```

---

## 2. Gestion de la Base de Données

Si vous venez de récupérer le projet ou si le schéma de la base est incohérent, suivez cette procédure pour repartir sur une base propre.

### A. Réinitialisation du Schéma (Reset complet)
En cas de conflit, il est conseillé de vider le dossier `migrations/` (ne gardez que le fichier `.gitignore`) avant de générer une migration unique :

```bash
    # 1. On supprime toutes les tables existantes
    php bin/console doctrine:schema:drop --force --full-database
    
    # 2. On génère une migration "propre" basée sur les entités actuelles
    php bin/console make:migration
    
    # 3. On applique la migration pour créer les tables sur la base DEV
    php bin/console doctrine:migrations:migrate --no-interaction
```

### B. Génération des données (Fixtures & Factories)
Nous utilisons Zenstruck Foundry pour peupler la base avec des données aléatoires (Faker).

Pour remplir la base de DÉVELOPPEMENT :
```bash
    php bin/console doctrine:fixtures:load --no-interaction
```

## 3. Comptes de Test
Le système génère des dizaines d'utilisateurs aléatoires, mais un compte statique est toujours créé pour faciliter la connexion durant le développement et les tests :

- Email	             ```test@example.com```
- Mot de passe	     ```password```

## 4. Lancement des Tests
Le projet utilise Codeception pour les tests fonctionnels.

1. Préparer la base de test
   Assurez-vous que la base de test est synchronisée avec vos dernières entités :

```bash
    php bin/console doctrine:schema:update --force --env=test
    php bin/console doctrine:fixtures:load --env=test --no-interaction
```
2. Exécuter les tests

```bash
    # Lancer l'intégralité de la suite de tests
    php vendor/bin/codecept run
    
    # Lancer spécifiquement les tests Host Reviews
    php vendor/bin/codecept run tests/Controller/Host_reviews/Host_reviewsCest.php
```

## 5. Lancer le Projet
Démarrez le serveur local Symfony :

```bash
    composer start
```

Accès URL : http://localhost:8000
