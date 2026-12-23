<img src=".github/project-cover.svg" width="100%" alt="Men’s Salon, with a turning barber pole and appointments being booked, accepted and invoiced">

# Men's Salon Management System

A PHP and MySQL site for a barber shop. Customers book appointments online, and the shop accepts them, records the services and creates the invoice.

[Customer site](MenSalon/msms/) · [Admin desk](MenSalon/msms/admin/) · [Technical notes](DOCUMENTATION.md)

## For customers

- Browse [services and prices](MenSalon/msms/service-list.php).
- Sign up, then [book an appointment](MenSalon/msms/appointment.php).
- See on a [personal dashboard](MenSalon/msms/dashboard.php) whether it was accepted.

## For the shop

- Accept or reject new appointments, and search past ones.
- Manage services, customers and newsletter subscribers.
- Assign services to a customer and create an invoice.
- Read sales and appointment reports for any range of dates.
- Edit the About and Contact pages.

## Run it

You need PHP 7.4 or newer with `mysqli`, and MySQL or MariaDB. XAMPP and WAMP both work.

1. Copy `MenSalon/msms` into your web server's folder.
2. Create a database called `msmsdb` and import [`msmsdb.sql`](MenSalon/SQL%20File/msmsdb.sql).
3. Set your database login in [`includes/dbconnection.php`](MenSalon/msms/includes/dbconnection.php) and [`admin/includes/dbconnection.php`](MenSalon/msms/admin/includes/dbconnection.php).
4. Open `/msms/` for the customer site and `/msms/admin/` for the admin desk.

## Before you use it for real

The SQL file includes sample accounts, among them an administrator. Delete them and create your own. This began as a study project, so have its login and password handling reviewed before it holds real customer data.
