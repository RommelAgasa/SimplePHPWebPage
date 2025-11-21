# LabSheet17 - Project

Short demo web project for LabSheet17. This repository contains a small PHP application that uses Composer for autoloading and a simple MVC-like structure with `Views`, `Repositories`, and `Interfaces`.

## What is included
- `index.php` — application entry
- `Data/Database.php` — database connection helper
- `Interfaces/` — project interfaces (e.g. `IOrder.php`)
- `Repositories/` — repository implementations (e.g. `OrderRepository.php`)
- `Views/` — view templates and assets
- `vendor/` — Composer dependencies (ignored by default)

## Prerequisites
- PHP 7.4+ (or the version required by your environment)
- Composer (for dependency/autoload management)
- A web server such as XAMPP (recommended for Windows) or the PHP built-in server for quick testing.

## Quick setup
1. From the project root, install dependencies (if `composer.json` requires them):

```bat
composer install
```

2. Run locally using XAMPP: place the project folder under XAMPP's `htdocs` (already assumed here) and open http://localhost/<project-folder>/ in your browser.

Alternatively, run the built-in PHP server from the project root (for quick testing):

```bat
php -S localhost:8000
```

and open http://localhost:8000/ in your browser.

## Git and .gitignore
A sensible `.gitignore` has been added to exclude `vendor/`, `.env` files, IDE settings, OS artifacts, and other generated content. If you have already committed `vendor/` or other files you want ignored, remove them from the index first:

```bat
git rm -r --cached vendor
git add .gitignore
git commit -m "Add .gitignore and stop tracking vendor/"
```

For reproducible installs, keep `composer.lock` tracked in application repositories.

## Notes
- If the project requires a database, update `Data/Database.php` with local credentials (don’t commit secrets — use `.env` or environment variables).
- If you want, I can also add a minimal CONTRIBUTING or LICENSE file, or commit these changes to your git repo.
"# product-management-app" 
