# phpnitro/format

Formatage (nombres, devises, dates) + opérations conscientes des grapheme clusters.

Fait partie de [PhpNitro](https://github.com/phpnitro/phpnitro) — un framework PHP qui compile vers de vraies apps Android natives (moteur de rendu Canvas, pas de WebView).

## Installation

```bash
composer require phpnitro/format
```

## Usage

```php
use Engine\Format\Characters;

Characters::length('a🇫🇷b'); // 3, pas 5
```

## Licence

MIT
