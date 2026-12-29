# Security — plugin WordPress de durcissement

Plugin WordPress qui regroupe dans une page d'administration les réglages de sécurité courants d'un site.

## Fonctionnalités

- **Limitation des tentatives de connexion** : verrouillage temporaire après plusieurs échecs sur `wp-login`
  (suivi par transient, message à l'utilisateur).
- **Restriction de l'API REST** : accès réservé aux administrateurs, ou aux administrateurs et éditeurs.
- **Masquage de la version de WordPress** dans l'en-tête, le flux RSS et les URL des scripts et styles.
- **Intégrité des ressources (SRI)** : ajout de l'attribut `integrity` sur les scripts et styles externes.
- **Gestion du `.htaccess`** depuis l'administration : sauvegarde automatique, restriction par adresse IP,
  protection des fichiers `.htaccess` / `.htpasswd`.
- **Commandes WP-CLI** pour réinitialiser le `.htaccess` d'administration et sa sauvegarde.
- Page d'options en onglets (connexion, htaccess, autres).

## Installation

Copier le dossier dans `wp-content/plugins/`, puis activer **Security** dans l'administration WordPress.

```bash
composer install   # dépendances de développement (tests)
```

## Tests

Tests unitaires avec PHPUnit et WP_Mock :

```bash
vendor/bin/phpunit -c tests/phpunit.xml
```

## Licence

GPL v2 ou ultérieure.
