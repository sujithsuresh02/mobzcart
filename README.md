# Mobzcart

Mobzcart is an Express and EJS-based e-commerce application for browsing mobile products, managing an account, placing orders, and providing an administration area for store management.

## Tech Stack

- Node.js
- Express
- EJS and Express EJS Layouts
- MongoDB and Mongoose
- bcrypt
- express-session
- Multer
- Razorpay
- Twilio
- Chart.js
- CSS and JavaScript

## Features

- User registration and login
- Product catalog and browsing
- Shopping cart and checkout workflows
- Order management
- Wishlist support
- Product image uploads
- Coupon and voucher handling
- Online payment integration
- OTP-related authentication flows
- Admin product, category, and order management
- Store analytics and reporting views

## Project Structure

```text
mobzcart/
├── controllers/
├── helpers/
├── middlewares/
├── models/
├── routes/
├── views/
├── public/
├── multer/
├── ImageUpload/
├── allKeys/
├── bin/
├── app.js
└── package.json
```

## Prerequisites

- Node.js 16 or later
- npm
- MongoDB
- Razorpay account for payment testing
- Twilio account for SMS or OTP features

## Installation

```bash
git clone https://github.com/sujithsuresh02/mobzcart.git
cd mobzcart
npm install
```

## Environment Configuration

Create a `.env` file in the project root. The application reads `MONGO_URL` through `models/mongoConnection`, and related integrations may require additional credentials.

Example structure:

```env
MONGO_URL=mongodb://127.0.0.1:27017/mobzcart
PORT=3000
```

Add payment and SMS credentials only when those features are used. Review the source files under `allKeys`, `helpers`, and `controllers` before exposing or committing configuration values.

Never commit real credentials or secret keys to the repository.

## Running the Application

```bash
npm start
```

The package script starts the application with nodemon at `./bin/www`. By default, the server may be available at `http://localhost:3000` unless the port is configured elsewhere.

## Application Areas

- `/` — customer-facing routes
- `/admin` — administrator routes

The EJS views are served from `views`, and static assets are served from the `public` directory.

## Development Notes

- MongoDB connection logic is initialized in `app.js`.
- Session configuration is defined in `app.js`; change the development session secret before deployment.
- Image upload middleware and upload directories are handled separately from static assets.
- The 404 and application error pages are rendered through EJS views.

## Security Recommendations

Before deploying, replace hard-coded secrets, use environment variables for every third-party credential, configure secure session cookies, enable HTTPS, and review authentication and authorization middleware.

## Contributing

1. Fork the repository.
2. Create a branch for your change.
3. Test locally with MongoDB running.
4. Open a pull request.

## License

No license is currently declared in this repository. All rights remain with the repository owner unless a license is explicitly added.
