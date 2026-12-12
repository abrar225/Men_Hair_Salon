<img src=".github/project-cover.svg" width="100%" alt="Men’s Salon · Connect the service menu, appointments and admin desk.">

[Customer app](MenSalon/msms/) · [Documentation](DOCUMENTATION.md)

# Men's Salon Management System

A PHP and MySQL application for browsing salon services, booking appointments and managing customer records.

## Explore the application

- [Service list](MenSalon/msms/service-list.php) and [appointment form](MenSalon/msms/appointment.php)
- [Customer dashboard](MenSalon/msms/dashboard.php)
- [Administration](MenSalon/msms/admin/)

## Local development

Serve `MenSalon/msms` with a local PHP server and configure a dedicated MySQL development database. Review the schema in `MenSalon/SQL File` before importing. Use synthetic data and a fresh administrator account. Never deploy the bundled seed accounts.

Update both the [customer](MenSalon/msms/includes/dbconnection.php) and [admin](MenSalon/msms/admin/includes/dbconnection.php) database connections locally. Keep credentials outside committed source.

See [the technical notes](DOCUMENTATION.md) for more detail.
