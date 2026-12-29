# TradingPlatform

Application web Laravel pour suivre les cours de la Bourse de Casablanca et des cryptomonnaies, consulter son portefeuille et passer des ordres d'achat et de vente.

## Fonctionnalités

- **Authentification** : inscription, connexion et déconnexion.
- **Portefeuille (Wallet)** : un seul portefeuille par utilisateur, en MAD.
- **Bourse de Casablanca** : cours récupérés par web scraping.
- **Cryptomonnaies** : cours récupérés avec l'API de Binance.
- **Graphique** : chandeliers japonais sur plusieurs intervalles de temps.
- **Trading** : ordres `buy` et `sell`, enregistrés avec le statut `pending` (pas d'exécution réelle).

## Technologies

PHP 8.3 ou plus, Laravel 13, Blade, JavaScript (AJAX), MySQL / MariaDB.

## Installation

1. Démarrer MySQL (par exemple avec XAMPP) et créer la base de données :

```sql
CREATE DATABASE trading_platform CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. Installer le projet :

```bash
git clone https://github.com/Ibrahim-Ahidar/TradingPlatform.git
cd TradingPlatform
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
```

Sous Windows (cmd), remplacer `cp` par `copy`. Si besoin, modifier les paramètres `DB_*` dans `.env`.

## Lancement

```bash
php artisan serve
```

Dans un deuxième terminal, pour mettre à jour les prix automatiquement :

```bash
php artisan schedule:work
```

Ouvrir ensuite http://127.0.0.1:8000.

Compte de test : `test@example.com` / `password`

## Base de données

| Table | Contenu | Relations |
|---|---|---|
| `users` | Utilisateurs | un portefeuille, plusieurs ordres |
| `wallets` | Solde et devise | appartient à un utilisateur |
| `assets` | Actions et cryptomonnaies | plusieurs prix, plusieurs ordres |
| `market_prices` | Historique des prix | appartient à un actif |
| `orders` | Ordres d'achat et de vente | appartient à un utilisateur et à un actif |
