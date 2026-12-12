# Problem Statement

## Project name
Online Food Ordering System

## Problem statement
Customers often depend on phone calls or walk-in visits to order food, which leads to wrong orders, long waiting times and no visibility of delivery progress. Restaurants struggle to keep menus current and to receive orders reliably, while delivery partners lack a clear way to receive and update delivery tasks. This project designs an online platform that connects customers, restaurants and delivery partners, with an administrator managing the whole system. The platform will let customers browse menus, place and pay for orders and track delivery in real time, and will be built and released using DevOps practices.

## Target users
| User | What they do |
|---|---|
| Customer | Registers and logs in, browses restaurants and menus, adds food to cart, places and pays for orders, tracks delivery |
| Restaurant | Manages restaurant details, adds/updates menu items, receives, accepts and prepares orders |
| Delivery partner | Accepts delivery tasks and updates delivery status |
| Administrator | Manages users, restaurants and orders |

## Eight application features
1. **User accounts** - registration, login and profile
2. **Restaurant listing** - browse and search restaurants
3. **Food menu** - view items, descriptions and prices
4. **Shopping cart** - add, remove and change quantities
5. **Order placement** - address, confirmation and order ID
6. **Online payment** - payment method and transaction status
7. **Order tracking** - received, preparing, picked up, delivered
8. **Delivery management** - assign partner and update delivery

## Frontend, backend and database
| Layer | Role | Suggested technology |
|---|---|---|
| Frontend | Web/mobile UI used by customers, restaurants, partners and admin | React (web), React Native/Flutter (mobile), HTML/CSS/JS |
| Backend | Business logic and REST APIs for the eight features, authentication, payment integration | Node.js + Express (or Spring Boot / Django) |
| Database | Stores users, restaurants, menus, carts, orders, payments, delivery data | MySQL / PostgreSQL (MongoDB is also possible) |
