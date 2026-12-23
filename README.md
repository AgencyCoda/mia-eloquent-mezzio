# Instalación
1. Abrir public/index.php
```php
/** @var \Psr\Container\ContainerInterface $container */
$container = require 'config/container.php';

// Inicializar Database
Mia\Database\Eloquent::install($container);
```


1. composer coda-migrate
2. composer coda-make-migrate
## Branches

| Branch | PHP | Composer constraint |
|---|---|---|
| `main` | 8.5 | `dev-main` |
| `php84` | 8.4 | `dev-php84` |
| `v3` | 8.3 | `v3.x-dev` |
| `v2` | 7.3+ | `v2.x-dev` |
| `php73` | 7.3+ | `dev-php73` |
