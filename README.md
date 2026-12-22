# Mini Store

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A small online store built with Laravel. Visitors browse products by category and place an order request from the product page; the admin panel manages the catalog and receives the orders.

## Tech stack
- PHP, Laravel 8
- MySQL
- Livewire 2 for the storefront and admin screens
- AdminLTE and Bootstrap for the UI
- mcamara/laravel-localization (Arabic and English, with RTL support)
- spatie/laravel-backup for database backups
- Green API WhatsApp client

## Features
- Categories and sub-categories with images
- Products linked to a category and sub-category, with image and price
- Storefront product listing with category and sub-category filters
- Order form (name, phone, email, address, message) tied to a product
- New-order notification by email and by WhatsApp message, both set from the admin settings
- Admin panel for orders, products, categories, pages, contact messages and users with roles
- Contact page and editable static pages
- Database backup list, download and restore screens

## Getting started
1. `composer install`
2. Create a `.env` file with your database and mail settings
3. `php artisan key:generate`
4. `php artisan migrate --seed`
5. `php artisan storage:link`
6. `php artisan serve`
