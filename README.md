# Common | E-Commerce Application

A React-based beauty e-commerce website developed as a collaborative project at Keyin College.

The application allows users to browse products, view product details, manage their shopping cart and complete a simulated checkout.

## Application Preview

### Homepage

![Homepage](docs/screenshots/homepage.png)

### Shop

![Shop](docs/screenshots/shop.png)

### Product Details

![Product Details](docs/screenshots/product-details.png)

### Shopping Cart

![Shopping Cart](docs/screenshots/cart.png)

### Checkout

![Checkout](docs/screenshots/checkout.png)

## Features

- Dynamic product listings
- Individual product detail pages
- Shopping cart and quantity management
- Order summary and simulated checkout
- Form validation
- Loading and error handling
- Automated component testing

## Technologies

- React
- JavaScript
- HTML and CSS
- Vite
- React Router
- Material UI
- JSON Server
- Vitest and React Testing Library

## Application Architecture

```mermaid
flowchart LR
    A[React Components] --> B[Application State]
    B --> C[Fetch API]
    C <--> D[JSON Server]
    D <--> E[(db.json)]
```

React manages application state and communicates with JSON Server through HTTP requests. Product and cart data are stored in db.json.

## Running Locally

Clone the repository and install dependencies:

```bash
git clone https://github.com/VictoriaLeighSmith/common-ecommerce.git
cd common-ecommerce/final-sprint
npm install
```

Start JSON Server:

```bash
npm run server
```

In a separate terminal, start the React application:

```bash
npm run dev
```

Open the localhost URL provided by Vite.

## Testing

Component tests cover the shopping cart, product cards and footer.

```bash
npm test
```

## Contributors

- [Victoria Leigh Smith](https://github.com/VictoriaLeighSmith)
- [Megan Hickey](https://github.com/meganhickey)
