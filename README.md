# Patungan

**A Content Monetization Platform**

Patungan is a web-based content monetization application that allows creators to receive donations from their supporters. The platform provides donation management, balance top-ups, withdrawal requests, transaction history, and a dedicated donation overlay.

This project was built to explore and implement payment integration, authentication, database management, and real-time application features using Laravel.

## Features

- **Authentication** – User authentication and email verification.
- **Donation System** – Users can send donations to creators.
- **Balance Top-Up** – Users can add funds to their account.
- **Withdrawal** – Creators can submit withdrawal requests.
- **Bank Account Management** – Manage bank account information for withdrawals.
- **Donation History** – View received donation records.
- **Transaction History** – Track account transactions.
- **Donation Overlay** – Dedicated overlay endpoint using a unique token.
- **Payment Integration** – Integration with Xendit for payment processing.
- **Webhook Handling** – Handle payment and withdrawal webhook callbacks.

## Tech Stack

| Category | Technologies |
|---|---|
| Backend | PHP 8.2+, Laravel 12 |
| Frontend | Vue 3, Inertia.js 2 |
| Styling | Tailwind CSS |
| Database | SQLite / MySQL |
| Payment Gateway | Xendit |
| Real-time | Laravel Reverb |
| Cache / Redis | Predis |
| Build Tool | Vite |
| Development Tools | Laravel Telescope, Laravel Log Viewer |

## Getting Started

### Prerequisites

Make sure you have the following installed:

- PHP 8.2 or higher
- Composer
- Node.js and npm
- SQLite or MySQL
- Redis (if using Redis-based features)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/ardianilyas/patungan.git

cd patungan
```

**2. Install dependencies**

```bash
composer install
npm install
```

**3. Configure environment variables**

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

**4. Configure the database**

Update your `.env` file with your database credentials.

For SQLite, you can use:

```bash
touch database/database.sqlite
```

Then configure:

```env
DB_CONNECTION=sqlite
```

**5. Run database migrations**

```bash
php artisan migrate
```

**6. Configure payment integration**

Set up your Xendit credentials and the required payment configuration before testing payment and withdrawal features.

**7. Start the development server**

```bash
composer run dev
```

This command starts the Laravel server, queue listener, log output, and Vite development server concurrently.

Alternatively, you can run the services individually:

```bash
php artisan serve
```

```bash
npm run dev
```

## Project Structure

The application follows Laravel's standard project structure:

```text
patungan/
├── app/
│   ├── Events/
│   ├── Http/
│   │   └── Controllers/
│   ├── Models/
│   └── ...
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── factories/
│   └── seeders/
├── public/
├── resources/
│   ├── js/
│   └── ...
├── routes/
│   ├── web.php
│   ├── auth.php
│   └── settings.php
├── storage/
├── tests/
└── ...
```

## Learning Objectives

Through this project, I explored and practiced:

- Building web applications using Laravel and PHP.
- Applying Object-Oriented Programming (OOP) and MVC architecture.
- Implementing authentication and authorization.
- Working with database relationships and Eloquent ORM.
- Integrating third-party payment services.
- Handling payment webhooks.
- Building interactive interfaces with Vue 3 and Inertia.js.
- Working with queues and real-time application infrastructure.

## Author

**Ardian Ilyas**

GitHub: [@ardianilyas](https://github.com/ardianilyas)

---

*This project is part of my personal development portfolio.*
