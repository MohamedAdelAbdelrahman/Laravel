# Blog with posts, comments and GitHub login (Laravel)

A small blog application built with Laravel during the 3-month ITI training programme (2023), as a lab exercise in PHP back-end development.

## Features

- Posts: list, create, show, edit and delete (CRUD), with image upload
- Comments on posts, with delete
- Login and registration with Laravel's built-in authentication; protected routes need a signed-in user
- Sign-in with GitHub via Laravel Socialite (OAuth)
- MySQL database with Eloquent models (`User`, `Post`, `Comment`) and migrations

## Run locally

```bash
composer install
npm install && npm run build
cp .env.example .env      # set DB_* and, for GitHub login, GITHUB_CLIENT_ID / GITHUB_CLIENT_SECRET
php artisan key:generate
php artisan migrate
php artisan storage:link   # serves uploaded post images
php artisan serve
```

Then open http://localhost:8000/posts.

## Stack

PHP 8 · Laravel 9 · Eloquent ORM · Blade · Laravel Socialite · MySQL
