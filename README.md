# Salon Manager

A Windows program for running a beauty salon: bookings, sales, clients, staff commission, stock and profit. It works without internet, in Arabic and English.

**Built with:** Python, PySide6, Qt Quick (QML), SQLite, PyInstaller, Inno Setup · **Version:** 3.0

![Home screen with today's bookings](images/home.png)

## What it does

- **Appointments:** a day board with one column for each staff member. Bookings can be dragged to another time or person, and the program refuses if that person is busy.
- **Find a free time:** shows every time that still fits the chosen person and service length.
- **Days off:** weekly closing days, public holidays and staff leave, with a warning before booking on one.
- **Sales:** services and products on one bill, discounts, several payment methods, receipts and refunds.
- **Clients:** visit history, coming bookings and notes such as allergies, shown during the sale.
- **Staff:** commission worked out from the services each person did.
- **Profit:** sales minus product cost, commission and expenses, compared with the period before. Tables export to Excel.
- **Safety:** permissions for receptionists, a daily automatic backup and restore.

| Appointments | New sale |
| --- | --- |
| ![Appointments board](images/appointments.png) | ![New sale](images/new-sale.png) |

Reports in Arabic:

![Reports in Arabic](images/reports-arabic.png)

## How it is built

```mermaid
flowchart TD
    A[QML screens and<br/>shared components] --> B[View models<br/>one per screen]
    B --> C[Business rules<br/>no interface code]
    C --> D[(SQLite)]
```

- **The screens hold no rules or calculations.** They can be redesigned without touching how money is counted.
- **Switching language never changes the data.** Values are stored in one form and translated when shown.
- **Activation uses Ed25519 signatures.** The program holds only the public key.
- 154 automated tests cover the business rules, every screen in both languages and themes, and missing translations. The build stops if a test fails.
- One setup file installs it for the current user, without an administrator password.

## About this repository

This page describes the project. All names and figures in the pictures are sample data. The source code is private because it is a commercial product.

Developed by [Mohamed Abdel-Moneim](https://github.com/mabdelmoneim) at [SKLSTECH](https://sklstech.org).
