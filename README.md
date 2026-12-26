
# Enhanced Library Management System

An enhanced version of the original Library Management System developed for IT 373.

## Added Features

### 1. Dashboard Analytics
- Total Books
- Total Categories
- Unique Authors

### 2. Category Filter
- Filter books by category.
- Easily browse library collections.

### 3. Improved Search
- Search books by title.
- Search by author.
- Search by publication year.

### 4. Book Sorting
- Sort by title.
- Sort by author.
- Sort by publication year.
- Ascending and descending order.

## Existing Features
- User Authentication
- Book Management
- Add, View, Edit, and Delete Books
- Category Management
- Database Integration
- Pagination

## Technologies
- PHP
- Laravel
- SQLite
- HTML
- CSS
- JavaScript

## Installation

1. Install dependencies:

   composer install

2. Create environment file:

   copy .env.example .env

3. Generate application key:

   php artisan key:generate

4. Create database/database.sqlite.

5. Run migrations and seeders:

   php artisan migrate --seed

6. Install frontend dependencies:

   npm install

7. Build frontend assets:

   npm run build

8. Start the application:

   php artisan serve

9. Visit http://127.0.0.1:8000/books

## Original Repository

https://github.com/vsogrimen/3a-it-373-library-system

## Project Purpose

This project enhances the original Library Management System
with dashboard analytics, category filtering, improved search,
book sorting, and an improved user interface.

