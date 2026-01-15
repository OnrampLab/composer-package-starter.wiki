# Getting Started

This guide will help you create a professional PHP package using our template.

## Prerequisites

- **PHP 8.4+** installed
- **Composer 2.7+** installed
- **Git** for version control
- **GitHub account**

## Installation

```bash
composer create-project onramplab/composer-package-starter your-package-name
cd your-package-name
```

## Initial Setup

### 1. Update composer.json

Edit with your package details:

```json
{
    "name": "your-vendor/your-package-name",
    "description": "Your package description"
}
```

### 2. Update Namespace

Replace `OnrampLab\\ComposerPackageStarter` with your namespace in:
- `composer.json`
- All PHP files

### 3. Update README

Customize with your package information.

## Development Workflow

```bash
# Run tests
composer test

# Static analysis
composer analyse

# Code style
composer lint

# All checks
composer check
```

## Next Steps

- [Development Best Practices](Development-Best-Practices)
- [About OnrampLab](About-OnrampLab)
