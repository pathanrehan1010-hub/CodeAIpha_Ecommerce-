# MONOSTORE - MERN Stack E-Commerce Website

MONOSTORE is a modern full-stack e-commerce web application built using the MERN stack. It provides a smooth online shopping experience with user authentication, product management, shopping cart, checkout, order management, and an admin dashboard.

## Features

### User Features
- User Registration and Login
- Secure JWT Authentication
- Browse Products
- Product Category Filtering
- Add Products to Cart
- Increase and Decrease Product Quantity
- Remove Products from Cart
- Checkout and Cash on Delivery
- View My Orders

### Admin Features
- Admin Dashboard
- View Total Products and Orders
- Add New Products
- Edit Existing Products
- Delete Products
- View Customer Orders
- Update Order Status

## Technologies Used

### Frontend
- React.js
- Vite
- JavaScript
- CSS
- Axios
- React Router
- Lucide React

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Bcrypt.js

### Tools
- Visual Studio Code
- Git and GitHub
- Postman
- MongoDB Atlas

## Project Structure

```text
MONOSTORE/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── AdminDashboard.jsx
│   │   ├── App.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Checkout.jsx
│   │   ├── MyOrders.jsx
│   │   └── main.jsx
│   └── package.json
│
├── middleware/
├── models/
├── routes/
├── server.js
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/pathanrehan1010-hub/MONOSTORE.git
```

### 2. Install Backend Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root.

Add your own configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Never share your real environment variables publicly.

### 4. Start Backend Server

```bash
node server.js
```

Backend runs at:

http://localhost:5000

### 5. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 6. Start Frontend

```bash
npm run dev
```

Frontend runs at:

http://localhost:5173

## Admin Dashboard

Open:

http://localhost:5173/admin

Login with an account that has the admin role.

## Future Improvements

- Online Payment Gateway
- Product Search
- Product Reviews and Ratings
- Wishlist
- Responsive UI Improvements
- Live Deployment

## Author

**Pathan Rehan Khan**

GitHub: https://github.com/pathanrehan1010-hub

## License

This project is created for learning and portfolio purposes.