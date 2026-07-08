# AGENTS.md

## Cursor Cloud specific instructions

### What this project is
A **CodeIgniter 2.1.2** web app demonstrating **HMVC** (wiredesignz Modular Extensions, in `application/third_party/MX/`) and template separation (Phil Sturgeon Template library, `application/libraries/Template.php`). There are two front controllers:
- `index.php` — front-end site; modules live in `application/front-modules/`, templates in `application/templates/front/`.
- `admin/index.php` — back-end site; modules live in `application/back-modules/`, templates in `application/templates/admin/`.
The default controller is `welcome` (see `application/config/routes.php`).

### Runtime requirements (important, non-obvious)
- **PHP 5.6 is required — do NOT use PHP 7/8.** The app relies on the legacy `mysql_*` driver (removed in PHP 7) configured in `application/config/database.php`, plus `each()`, `create_function()`, and curly-brace access used by the framework/HMVC libraries. `php` on the VM already points at PHP 5.6.
- **Database is autoloaded** (`application/config/autoload.php` loads `database`) with `autoinit=TRUE` and `db_debug=TRUE`, so a DB connection is opened on **every** request. If the DB is down/misconfigured, every page shows a CodeIgniter DB error instead of content. Config: host `localhost`, user `root`, password `bhuban`, database `html-slicing`, table prefix `slidb32_` (MariaDB is used as the drop-in MySQL server).
- **`application/controllers/` must exist** even though all real controllers live in modules. CI core resolves the module controller path as `application/controllers/../<offset>/...`; if the `application/controllers/` directory is missing, the `..` traversal fails and every request errors with "Unable to load your default controller." Git does not track empty dirs, so `application/controllers/index.html` is committed to keep the directory present.
- A benign notice `Only variable references should be returned by reference` (`system/core/Common.php` line 257) is printed at the top of pages. This is expected for CI 2.1.2 under PHP 5.6 in `development` mode (`E_ALL`) and does not affect functionality. Do not patch framework code to hide it.

### Running (dev)
1. Start the DB (not started automatically): `sudo service mariadb start`
2. Start the dev server from the repo root: `php -S 0.0.0.0:8000`
   - Front-end: `http://localhost:8000/`
   - Admin: `http://localhost:8000/admin/`

If the `html-slicing` database is ever missing, recreate it and the app user:
```
sudo mysql -e "CREATE DATABASE IF NOT EXISTS \`html-slicing\` CHARACTER SET utf8 COLLATE utf8_general_ci;"
sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('bhuban'); FLUSH PRIVILEGES;"
```

### Lint / test / build
- **Lint:** `php -l <file>` (PHP syntax check). There is no build step.
- **Tests:** none — there is no Composer/PHPUnit/npm setup in this repo.
