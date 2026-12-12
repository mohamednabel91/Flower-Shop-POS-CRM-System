# Flower Shop POS & Customer Order Management System

Version 3.1.0 | Python Desktop Application | Closed-source portfolio showcase

More of my work: [mohamed-nabel.pages.dev](https://mohamed-nabel.pages.dev)

I developed this project while learning Python, following discussions with a flower shop professional about everyday retail operations and custom customer orders. The aim was to turn practical business requirements into a desktop application, rather than build a generic inventory-based POS.

## Features

- Custom floral orders with multiple packages, editable prices, quantities and design notes.
- Package catalog with add, edit and delete functions.
- Customer profiles, phone-based lookup, order history and repeat orders.
- Fixed KWD or percentage discounts and three-decimal order totals.
- Requested delivery dates, edited part by part (day, month, year) and set to tomorrow by default, plus customer address/notes.
- Light and dark appearance with a one-click switch.
- New orders open in a centered window above the main screen, with keyboard shortcuts for adding items and saving.
- A4 PDF order receipts and receipt regeneration.
- Excel reports covering sales, daily and monthly summaries, packages and customers.
- Local JSON storage and previous-file backups.

## Technology

Python, CustomTkinter, Tkinter/TTK, Pandas, OpenPyXL, FPDF, JSON and object-oriented programming.

The application separates the desktop interface, business logic, package model and reporting functions.

## Development journey

The project began as a command-line inventory and sales exercise (V1). It evolved into a graphical application focused on made-to-order packages (V2), then into the current V3 desktop workflow with customer lookup, repeat orders and reporting refinements.

V3.0.1 refined the PDF table layout and KWD formatting, and added an isolated fictional demo dataset.

V3.1.0 reworks the order screen. The order window now stays centered over the main screen instead of jumping around, the delivery date can be edited with the keyboard and starts on tomorrow because most orders are for the next day, and the interface has a rose and leaf palette with a light and dark mode. The About dialog was refreshed as well.

## Screenshots

All screenshots use fictional demo data. The saved dataset contains five orders, four customers and five package templates, with a gross order value of 240.000 KWD, discounts of 10.000 KWD and a net order value of 230.000 KWD. The custom order screenshot shows an unsaved draft. The interface screenshots were taken on V3.1.0.

### Main dashboard

Recent orders and editable package catalog.

![Main dashboard](screenshots/01_main_dashboard.webp)

### Custom order and returning customer

Two packages, custom design notes and a 10% discount, producing a draft total of 76.500 KWD.

![Custom order and returning customer](screenshots/02_custom_order.webp)

### Customer order history

Returning customer with two orders totaling 105.000 KWD.

![Customer order history](screenshots/03_customer_history.webp)

### Dark mode

The same screen after switching to the dark appearance.

![Main dashboard in dark mode](screenshots/09_main_dashboard_dark.webp)

### PDF order receipt

Itemized order INV-0001 with a 10% discount and a total of 45.000 KWD.

![PDF order receipt](screenshots/04_pdf_invoice.webp)

### Excel sales report

Five orders with subtotal, discounts and net order values.

![Excel sales report](screenshots/05_sales_report.webp)

### Monthly and daily summaries

Order values grouped by month and day.

![Monthly and daily summaries](screenshots/06_monthly_daily_summary.webp)

### Customer report

Four fictional customer profiles with order counts and cumulative order values.

![Customer report](screenshots/07_customer_report.webp)

### Package catalog report

Five package templates with default prices and descriptions.

![Package catalog report](screenshots/08_package_catalog.webp)

## Scope and availability

This is an independent learning project inspired by real retail requirements. It is not presented as a deployed or commercially adopted system. It records orders and their values, not verified payment transactions, and does not track physical flower stock.

This public repository is for portfolio documentation and screenshots only. Source code, executable files and operational data are not distributed.

## Contact

For a demo, custom workflow automation or commercial inquiries:

- **Author:** Mohamed Nabel - Procurement, Operations & Python Application Development
- **LinkedIn:** [Mohamed Nabel Abdeldayem](https://www.linkedin.com/in/mohamed-nabel-abdeldayem-b80174a5)
- **GitHub:** [mohamednabel91](https://github.com/mohamednabel91)
- **Website:** [mohamed-nabel.pages.dev](https://mohamed-nabel.pages.dev)
- **Location:** Kuwait (GCC & remote inquiries welcome)

© 2026 Mohamed Nabel. All rights reserved.
