# AGENTS.md

## Cursor Cloud specific instructions

This repository is a minimal PHP project. Its entire application is `index.php` at the
repo root, which outputs static text via `echo`. There is no framework, package manager
(`composer.json`), build step, or test suite.

### Runtime
- The only dependency is the PHP runtime (`php-cli`, currently PHP 8.3). It is provided by
  the environment; no project dependencies need installing.

### Run / lint (development)
- Lint (syntax check): `php -l index.php`
- Run once (CLI): `php index.php`
- Run as a dev web server: `php -S 127.0.0.1:8080 -t /workspace`
  then open `http://127.0.0.1:8080/index.php`.
- The document root passed to `-t` is arbitrary; point it at any folder you want to serve.

### Notes
- There is no automated test framework in this repo; validate changes with `php -l` and by
  requesting the page from the built-in server.
