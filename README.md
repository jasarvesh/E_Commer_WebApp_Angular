# Angular E-Commerce Web Application

This repository contains a full-featured **e-commerce web application** built using **Angular** and **Google Firestore** as the database. The application supports separate **Seller** and **Buyer** logins, allowing sellers to manage products and buyers to browse, purchase, and interact with products in real-time.

## Features

- **Buyer Functionality**
  - User registration and login
  - Browse products by category
  - Add products to cart and place orders
  - View order history

- **Seller Functionality**
  - Seller registration and login
  - Add, update, and remove products
  - Manage orders from buyers
  - Real-time product and order updates via Firestore

- **Authentication**
  - Secure login system for buyers and sellers
  - Firestore authentication with role-based access

- **Database**
  - Google Firestore used for real-time database operations
  - Stores users, products, and orders efficiently

## Tech Stack

- **Frontend:** Angular 15+  
- **Database:** Google Firestore  
- **Authentication:** Firebase Authentication  
- **Hosting:** Can be deployed on Firebase Hosting or any static hosting service

## Installation and Setup

### Prerequisites

- Node.js 18+ and npm installed
- Angular CLI installed globally:

```bash
npm install -g @angular/cli
Steps
Clone the repository:

bash
git clone https://github.com/your-username/your-repo-name.git
Navigate to the project folder:

bash
cd your-repo-name
Install dependencies:

bash
Copy code
npm install
Configure Firebase:

Create a Firebase project at Firebase Console

Add a web app and copy the Firebase configuration

Replace the config in environment.ts with your Firebase project details

Run the application locally:

bash
ng serve
Open your browser at http://localhost:4200

Deployment
Can be deployed using Firebase Hosting:

bash
ng build --prod
firebase deploy
Folder Structure
src/app – Contains Angular components, services, and modules

src/environments – Firebase configuration files

assets – Images, icons, and static files

Future Enhancements
Payment gateway integration

Product search and filtering

User reviews and ratings

Admin dashboard for managing users and orders
