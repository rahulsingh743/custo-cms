# Custo-CMS (Custom Laravel CMS)

## Short description

A lightweight custom Content Management System (CMS) built with Laravel. Provides page management, media library, user roles & permissions, and a simple theme system tailored for small to mid-size projects.

## Quick Git guide

- Initialize: `git init` (only if repo not initialized).
- Branching:
  - `main` (stable production)
  - `develop` (integration)
  - `feature/<name>` (new features)
  - `fix/<issue>` (bug fixes)
- Commit messages: use imperative style, reference issue/ ticket id when applicable (e.g., "Add media upload validation (#123)").
- Pull Requests: target develop for features, include description, testing steps, and screenshots if UI changes.
- Tags: use semantic versioning for releases (v1.0.0).

## Prerequisites

- PHP 8.x (check composer.json)
- Composer
- MySQL or compatible DB
- Node.js & npm/yarn (for frontend assets)
- Git

## Setup (local)

1. Clone repository:

   `git clone <repo-url> c:\work\custo-cms`

2. Install PHP dependencies:

   ```bash
   cd c:\work\custo-cms
   composer install
   ```

3. Copy env and generate key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Configure .env (DB, mail, app url)
5. Install frontend dependencies and build:

   ```bash
   npm install
   npm run dev   (or npm run build for production)
   ```

6. Run migrations & seeders:

   ```bash
   php artisan migrate --seed
   ```

7. Create storage symlink:

   ```bash
   php artisan storage:link
   ```

8. Start local server:

   ```bash
   php artisan serve
   ```

## Common artisan & git commands

- Migrate: `php artisan migrate`
- Rollback: `php artisan migrate:rollback`
- Seed: `php artisan db:seed`
- Queue worker: `php artisan queue:work`
- Tests: `php artisan test`
- Create branch: `git checkout -b feature/your-feature`
- Push: `git push origin feature/your-feature`

## Project structure (high level)

- `app/` — core application logic, models, services
- `database/` — migrations and seeders
- `resources/views/` — Blade templates (themes & admin)
- `resources/js/css` — frontend assets
- `routes/web.php` & `api.php` — routing
- `public/` — compiled assets and entrypoint

## Custom CMS overview

- Pages: dynamic page builder with blocks/components.
- Media: upload, library, basic image processing.
- Users & Roles: role-based access for admin/editor roles.
- Settings: central settings table for site options.
- Themes: simple blade-based themes and overrides.

## Deployment tips

- Use environment variables (do not commit .env).
- Run migrations and optimize:

  ```bash
  php artisan migrate --force
  php artisan config:cache
  php artisan route:cache
  php artisan view:cache
  ```

- Use a process manager (supervisor) for queue and workers.

## Contributing

- Open issues for bugs/features.
- Follow branch and commit conventions.
- Include tests for important logic when possible.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## Contact

For developer onboarding or architecture questions, refer to docs/ or contact the repository maintainer.
