# HOURS Gym Management Application

A PHP and MySQL web application for a gym, combining public-facing gym information with member, trainer, and administration pages.

## Project Overview

HOURS Gym provides a website for presenting gym programs and packages, alongside account-based tools for managing class bookings, packages, subscriptions, and payment records. It is intended for gym members and staff who use a browser to access these services.

The public pages are primarily informational. Member and staff workflows are implemented as server-rendered PHP pages that read and update a MySQL database.

## Screenshots

The supplied screenshots are stored directly in this documentation folder. They have not been moved or modified. Nine representative, non-sensitive screenshots are included below; screenshots containing prefilled login details or populated user/payment records are intentionally omitted.

### Public pages

![Home page](Screenshot%20From%202026-12-09%2000-51-35.webp)

![Home page features](Screenshot%20From%202026-12-09%2000-51-41.webp)

![About page](Screenshot%20From%202026-12-09%2000-51-48.webp)

![Programs and classes page](Screenshot%20From%202026-12-09%2000-51-52.webp)

![Package listing](Screenshot%20From%202026-12-09%2000-52-03.webp)

![Contact page form](Screenshot%20From%202026-12-09%2000-52-07.webp)

![Custom not-found page](Screenshot%20From%202026-12-09%2000-54-26.webp)

### Administration forms

![Add subscription form](Screenshot%20From%202026-12-09%2002-06-37.webp)

![Add package form](Screenshot%20From%202026-12-09%2002-14-00.webp)

These are desktop screenshots; mobile layouts have not been independently verified.

## Features

### Public website

- Home, about, programs, trainers, pricing, and contact pages.
- Public package catalogue populated from the database.
- Login and member registration pages.
- Custom not-found page and extensionless routes configured through Apache rewrite rules.

### Member pages

- Member dashboard and profile information.
- Class schedule browsing and class booking.
- Package purchase using the member's recorded balance.
- Package and remaining-session views.
- Subscription and payment history pages.
- Booking cancellation by removing a booking record.

### Staff pages

- Administration pages for users, trainers, classes, packages, subscriptions, and payment records.
- Revenue-report and dashboard pages.
- Trainer-facing dashboard and class-related pages.

The implementation provides manual payment-record management; no payment gateway integration was identified. Some dashboard activity and health indicators are hard-coded presentation values rather than database-backed tracking.

## Technologies Used

### Frontend

- HTML and CSS.
- Bootstrap 5.3.
- JavaScript.
- Responsive layout styles are present in the source; only desktop screenshots were supplied.

### Backend

- PHP 8.0 or later (the code uses PHP 8 string helper functions).
- MySQLi for database access.
- PHP sessions for signed-in user state.
- Apache `.htaccess` rewrite rules for extensionless URLs.

### Database

- MySQL-compatible database (MySQL or MariaDB).
- SQL migrations under `db/migrations/`.

### Frameworks and libraries

The application does not use a PHP or JavaScript application framework. Browser libraries are loaded from CDNs:

- Bootstrap 5.3.
- Font Awesome 6.4.
- Bootstrap Icons 1.10.5.
- jQuery 3.6/3.7.
- Select2 4.1 release candidate.
- Chart.js.
- Google Fonts (Cairo and Poppins).

### Tools and external services

- UI Avatars is used to generate some displayed avatars from names.
- No external payment or email-delivery integration was found.
- No `composer.json` or `package.json` dependency manifest is present.

## Project Structure

| Path | Responsibility |
| --- | --- |
| `config.php` | Loads database settings and initializes the MySQLi connection. |
| `.env.example` | Names the supported database environment variables without containing deployment credentials. |
| `.htaccess` | Apache URL rewriting and PHP/server directives. |
| `includes/` | Shared authentication, page layout, navigation, and utility code. |
| `admin/` | Administration pages and management workflows. |
| `trainer/` | Trainer-facing pages. |
| `user/` | Member dashboards, bookings, packages, subscriptions, and payments. |
| `assets/` | Stylesheets, images, and frontend scripts. |
| `db/migrations/` | Four incremental SQL migrations; these do not create the complete initial database schema. |
| `documentation/` | This README and the screenshots supplied with the project. |

Most request handling, SQL operations, and HTML rendering are implemented in page-level PHP files rather than separate controller and model layers.

## Application Architecture

1. A browser requests a page or submits a form.
2. Apache rules in the root `.htaccess` map extensionless URLs to PHP files.
3. PHP loads the shared configuration, opens a MySQLi connection, and uses sessions for login state.
4. Page-level PHP code validates input, performs database operations, and renders HTML. Shared include files provide common layout and authentication helpers.
5. The browser renders the page and loads frontend libraries from their configured CDNs.

Authentication uses PHP sessions, and password handling uses PHP's password hashing and verification functions. Role checks are present in the application, but their use is not consistent across every route; authorization coverage should be reviewed before production deployment.

## How It Works

- Visitors can browse informational pages and register for an account.
- Signed-in members can browse database-backed classes and packages. Booking and purchase workflows update database records.
- Package purchases use the member's recorded balance. Package sessions and expiry are checked by the relevant booking and package pages.
- Administrators manage gym records through PHP pages that submit form data to the server.
- Trainers have a separate set of pages for trainer workflows.

The public pricing and programs content is primarily static and is separate from the database-backed package catalogue and member booking flows.

## Installation and Setup

### Prerequisites

- PHP 8.0 or later with the MySQLi extension and a MySQL Native Driver (`mysqlnd`) where `mysqli_result::get_result()` is used.
- MySQL or MariaDB.
- Apache with `mod_rewrite`, `.htaccess` overrides enabled, and a PHP setup compatible with the PHP directives in `.htaccess`.
- Internet access for the frontend libraries loaded from CDNs.

Some hosting configurations, particularly PHP-FPM setups, do not allow `php_flag` or `php_value` directives in `.htaccess`. Confirm the host's supported configuration before deployment.

### Get the source and configure the database connection

```bash
git clone https://github.com/MOHEYJS/hours-gym.git
cd hours-gym
cp .env.example .env
```

Set `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASS` in `.env` to values for your own environment. Do not commit `.env` or put real credentials in documentation.

### Database setup

The repository does **not** contain the complete initial schema for core tables such as `user`, `trainers`, `classes`, `bookings`, `subscriptions`, and `payments`. The four included migrations add or modify parts of an existing schema; they are not sufficient to initialize a new empty database. Obtain or prepare a compatible base schema before applying them.

After the base schema is installed, apply the migrations in order, once each. For example, replace the uppercase connection placeholders with your database values; `-p` prompts for the password:

```bash
mysql -h HOST -u USER -p DATABASE < db/migrations/001_create_packages.sql
mysql -h HOST -u USER -p DATABASE < db/migrations/002_add_balance_to_user.sql
mysql -h HOST -u USER -p DATABASE < db/migrations/003_add_price_to_classes.sql
mysql -h HOST -u USER -p DATABASE < db/migrations/004_hosting_compatibility.sql
```

Check the migration files against the existing schema before running them. No migration runner or seeder is included, and the repository does not provide a default administrator account.

### Serve the application

Configure an Apache virtual host whose document root points to the project root, enable the required rewrite rules, and visit the host in a browser. The project does not define a supported PHP built-in-server/router command. Ensure that the PHP process can read `.env` and write the configured error log, while preventing public access to either file.

There is no Composer or npm install step defined by the project. Frontend libraries are requested from CDNs at runtime.

## Configuration

| Setting | Purpose |
| --- | --- |
| `DB_HOST` | MySQL server hostname. |
| `DB_NAME` | Application database name. |
| `DB_USER` | Database username. |
| `DB_PASS` | Database password. |
| Apache/PHP settings | URL rewriting, PHP error handling, and log behavior are configured in `.htaccess` and `config.php`. |

Only the four `DB_*` values above are read from `.env` by the current configuration code. A separate `DB_PORT` setting is not implemented. Review the PHP and Apache configuration supported by the target host; do not assume every `.htaccess` directive works on every hosting plan.

## Main Features Explained

### Authentication and roles

Login state is maintained in PHP sessions. Passwords are processed using PHP's password hashing and verification APIs. The application defines member, trainer, and administrator roles, with role checks implemented in shared and page-level code. Because route protection is not applied uniformly, the presence of roles should not be treated as proof that every sensitive page is protected.

### Classes and bookings

Members can view classes and submit bookings. Booking pages associate records with members and classes, and the code checks for an existing booking before creating another. Cancellation removes a booking record; a corresponding refund workflow was not identified. Capacity enforcement was not verified in the booking code.

### Packages and subscriptions

Packages are database-backed, and members can purchase them using a recorded balance. Package usage includes session and expiry data. Subscriptions are managed through separate pages and records; they are not the same workflow as purchasing a class package.

### Payment records and reports

Staff pages allow payment records to be managed and reported. These records are application data, not evidence of an external payment transaction: no payment processor integration was found.

### Contact page

The contact page displays a form, but the inspected form does not submit to a server-side contact handler. It should be treated as presentation only until a handler and delivery mechanism are implemented.

## Database Design

The repository does not include a full schema dump or initial-schema migration. The following table purposes are based on the SQL migrations and application queries; exact core-table definitions and constraints should be confirmed against the database used for deployment.

| Table | Observed purpose |
| --- | --- |
| `user` | Member/staff accounts, login data, roles, and the balance field added by migration `002`. |
| `trainers` | Trainer records used by class and administration pages. |
| `classes` | Class details, including the price field added by migration `003`. |
| `bookings` | Associations between members and classes, used by booking and reporting pages. |
| `subscriptions` | Member subscription records managed separately from packages. |
| `payments` | Payment records used by administration, member history, and reports. |
| `packages` | Package catalogue; created by migration `001`. |
| `user_packages` | Purchased package records and member package usage; created by migration `001`. |

Migration `001` creates `packages` and `user_packages` and defines their foreign-key relationships to the existing account and package tables. Later migrations add a balance column, add a class price column, and update payment types/indexes. The repository does not provide initial DDL for the other core tables, so their full columns, keys, and constraints cannot be documented reliably here.

## API Documentation

No separate REST/JSON API implementation was identified in the current application source. The features described here are exposed through server-rendered PHP pages and HTML forms; therefore, no API endpoint reference is provided.

## Future Improvements

The following are suggestions, not implemented features:

- Add and maintain a complete initial database schema and repeatable migrations/seeders.
- Standardize authorization checks and CSRF protection across every state-changing route.
- Add automated tests for authentication, booking, package usage, and administration workflows.
- Connect the contact form to a validated server-side handler and email/service provider.
- Integrate a payment provider if online payment processing is required.
- Replace hard-coded dashboard indicators with database-backed metrics.
- Add a booking refund/cancellation policy and enforce class capacity where required.
- Use a stable trainer identifier in class relationships instead of relying on display names.

## Author

No individual author attribution was found in the application source.

## Verification Notes

- The supplied 22 screenshots were reviewed; nine are referenced above. Captures showing prefilled login details or populated user/payment information are not embedded.
- Screenshot files were provided directly in `documentation/`; they were left in place rather than moved into a `screenshots/` subfolder.
- The project does not include a conventional automated test suite.
- `verify_system.sh` is a machine-specific helper and contains hard-coded local database settings. It is not a portable installation or production verification command; review and remove local credentials before publishing the repository.
