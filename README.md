# GAP Theme Login Form for Laravel

This project contains a stunning, premium login form following the GAP theme aesthetics (clean corporate navy, modern vibrant accents, glassmorphism, and smooth micro-animations). It includes both a static HTML demo and the complete set of Laravel files necessary to integrate into a real Laravel environment.

## 1. Visual Design Demo (No PHP required)
Since this repository only contains the UI and structural components, you can experience the design beautifully rendered right now by opening the static HTML demo.
Simply open `index.html` in your web browser (Chrome, Edge, Firefox, etc.) to see the live login layout and hover animations.

## 2. Laravel Integration
The repository contains actual PHP Laravel code structured properly. Once you install PHP and generate a Laravel project, simply drag-and-drop these files into it:

- **The Styles**: `public/css/gap-theme.css` - The beautiful CSS responsible for the presentation.
- **The View**: `resources/views/auth/login.blade.php` - The Blade template rendering the GAP form, with Laravel CSRF tokens, Session Alerts, and Error Reporting bindings.
- **The Controller**: `app/Http/Controllers/AuthController.php` - Handles standard Laravel authentication logic.
- **The Routes**: `routes/web.php` - Maps `/login` GET & POST routes to the new `AuthController`.

### Prerequisite
Ensure that you have followed the official Laravel Installation Guide to install PHP, Composer, and generate a new project using:
```bash
composer create-project laravel/laravel my-project
```
Then merge these directories (`app`, `public`, `resources`, `routes`) directly into your new project!
