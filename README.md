# Reproduction Repository

This repository is for reproducing the Filament PHP v3-v4 upgrade bug whereby persistent table sorts causes a TypeError when users remain logged in when the upgrade takes place.

## Replication

Install via composer:

```shell
composer install
```

Migrate and seed the database:

```shell
php artisan migrate --seed
```

Log in **with "remember me" selected** with the following credentials:

Username:
```text
test@example.com
```

Password:
```text
password
```

Upgrade Filament to V4 via composer:

```shell
composer require filament/filament:"^4.2" -W
```

Refresh the page and you should see the error:

```markdown
```
