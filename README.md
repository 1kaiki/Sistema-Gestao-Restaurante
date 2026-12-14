# Restaurant Management System

[Versão em português](README.pt-BR.md)

An app that connects waiters, cashier, management, kitchen, bar and the customer at the table in real time. Built as a two-person capstone project for the IT Technician program at Colégio SATC (2026), and currently being rolled out at Restaurante Garcia, a real restaurant in southern Brazil.

> The source code is private because this is a commercial product. This repository presents the project: the problem, the features, the technical decisions and the screens. I'm happy to demo the system live in an interview.

<p align="center">
  <img src="imagens/capa.jpg" width="820" alt="The app on the cashier's computer, the table tablet and the waiter's phone">
</p>

---

## The problem

In a busy restaurant, an order goes through many hands: the waiter writes it on paper and walks it to the kitchen, the cashier has to figure out what each table had, and the manager only finds out how much was sold at the end of the day. The result is lost orders, wrong bills, customers waiting to be served and no data to make decisions.

## The solution

A single app with one area for each role, where everyone sees the same information at the same moment:

| Role | What they do in the app |
|---|---|
| **Waiter** (phone) | Sees the table map (free, occupied, calling, asked for the bill, reserved), with each table assigned to the waiter who opened it, places orders from the menu, sends tickets to the kitchen and bar, marks what was delivered and sees how long each table has been waiting for food. |
| **Cashier** (computer or phone) | Takes payment (cash, Pix, debit, credit), splits the bill by person or by item, applies discounts with manager approval, books tables and closes the table. |
| **Manager** (computer) | Watches the dining room live, manages the menu, staff, tables, reservations, events and happy hour promotions, configures printers and tablets, and views reports by period, dish, payment method, staff and waiting time, with export to spreadsheet, PDF and Word. |
| **Customer** (table tablet) | Browses the menu with photos, builds their own order (size, extras, what to leave out, how to serve the drink), which the waiter confirms before it goes to the kitchen and bar, follows what has arrived, calls the waiter and asks for the bill. |
| **Kitchen and bar** | Receive the ticket printed automatically, split by station, containing only what changed since the last send. |

---

## Screens

> Images use fictional data from a demo database.

### Waiter

<p>
  <img src="imagens/garcom-mesas.png" width="230" alt="Table map">
  <img src="imagens/garcom-cardapio.png" width="230" alt="Menu for placing an order">
  <img src="imagens/garcom-comanda.png" width="230" alt="Order ticket with food delivery status">
  <img src="imagens/garcom-modo-escuro.png" width="230" alt="Dark mode">
</p>

Table map with one color per status, highlighted calls and food waiting time; searchable menu; ticket showing the delivery of each dish; and dark mode.

### Cashier

<img src="imagens/atendente-pagamento.png" width="800" alt="Payment screen in three steps: adjustments, payment method and confirmation">

Payment in three steps: adjustments if needed (discount, complimentary item, tax ID on the receipt), how the customer pays and confirmation, with the total always at the top. The bill can also be split by person or by item.

### Table tablet

<img src="imagens/tablet-inicio.png" width="800" alt="Table tablet home screen">

<img src="imagens/tablet-cardapio.png" width="800" alt="Tablet menu: tapping a price adds the dish to the order">

<img src="imagens/tablet-pedido.png" width="800" alt="Step-by-step dish customization on the tablet">

Customers build their own order: tapping a price adds the dish in that size, the menu marks what was already chosen and a green bar shows the running total. Dishes with options open a short step by step (remove an ingredient, add extras, leave a note). The waiter confirms the order before it goes to the kitchen and bar; a restaurant can also choose to send it straight to them.

### Manager

<img src="imagens/gerente-inicio.png" width="800" alt="Manager home dashboard">

<img src="imagens/gerente-relatorios.png" width="800" alt="Sales reports">

Dashboard with today's reservations, what needs attention right now (calls, late food) and the live dining room. Reports by topic, with export to spreadsheet, PDF and Word.

### Login

<img src="imagens/login.png" width="250" alt="Login screen">

Each employee signs in with their own account and lands directly in their role's area. Each tablet signs in with its table's account.

---

## My part in the project

- **Table tablet:** menu, self-service ordering with dish customization and sending the order to the waiter or straight to the kitchen and bar.
- **Waiter order flow:** adding items, sending tickets and tracking delivery for each table.
- **Full cashier module:** order validation before charging, discounts and payment methods.
- **Database:** modeling and maintaining the Firebase collections, together with my teammate.

## Tech stack

- **React Native + Expo**: a single codebase for Android, tablet and browser
- **Firebase Authentication**: sign-in and access roles
- **Cloud Firestore**: real-time database with role-based security rules
- **Cloud Functions**: server-side integrations (push notifications and electronic invoices, ready to deploy)
- **React Navigation**: one screen stack per role
- **Network thermal printing (ESC/POS)**: tickets for the kitchen and bar
- **GitHub Actions**: automated tests on every push

## Technical decisions and challenges

- **Real time without conflicts.** Tables, orders and calls update live on every device. Money operations (receiving payment, cancelling, moving a table) run inside **transactions**, so two cashiers on the same table never record the same sale twice.
- **Security on the server, not just on the screen.** Firestore rules check each user's role on every write. Hiding a button in the app is not treated as security. A table tablet can only see its own table, and the name of whoever made a reservation is kept in a document only staff can read.
- **Works offline.** If the connection drops, tickets and other actions are stored on the device and sent when the internet comes back, without duplicating or losing orders.
- **Business logic separate from the UI.** Bill calculation, splitting, cash register, waiting time and reports live in pure functions that are easy to test.
- **Automated tests.** More than 400 tests cover the logic, the database security rules and the screens in the browser. One of them runs a full restaurant day (reservation, tablet order, delivery, payment, refund) with one account per person and the real Firestore rules in the emulators. That test has already caught two bugs that tests with a mocked database missed.
- **Designed for the people using it.** Light and dark mode, large buttons for the dining room, one color per table status and clear messages instead of technical errors.

## Team

- **Kaiki Pereira Mariano**: [LinkedIn](https://www.linkedin.com/in/kaiki-mariano) · [GitHub](https://github.com/1kaiki)
- **Gustavo Budny**: [GitHub](https://github.com/Gustavobudny)

Contact: kaikipereiramariano@gmail.com
