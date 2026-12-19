# Multi-tenant Laravel on a single database

A working reference for single-database multi-tenancy in Laravel, the way I set it up in production: one database, a `tenants` table, and every tenant-owned row carrying a `tenant_id`.

It is built on the Laravel 13 + Livewire starter kit, so Fortify authentication, the Flux UI components and the usual Livewire structure come with it.

## How the tenancy works

- `app/Models/Tenant.php` is the tenant itself.
- `app/Concerns/BelongToTenant.php` is the trait every tenant-owned model uses. It adds the `tenant_id` relationship and scopes queries to the current tenant, so a controller or a Livewire component cannot accidentally read another tenant's rows.
- `app/Models/Post.php` and `app/Models/Comment.php` use the trait. `User` and `Tenant` are the shared models.
- `database/migrations/0000_01_01_000000_create_tenants_table.php` and `2026_07_13_150055_create_posts_table.php` are the schema side, including the foreign key that ties a post to a tenant.

## Running it

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install && npm run build
php artisan serve
```

Tests, static analysis and formatting:

```bash
php artisan test
phpstan analyse
pint --parallel
```

## What this does not do

It does not decide how a request becomes a tenant. Subdomain, path prefix or session are all reasonable, and the choice belongs to the product rather than to the trait. The trait and the schema are the part that stays the same either way.
