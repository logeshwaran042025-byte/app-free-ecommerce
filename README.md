# APP FREE – E-Commerce Demo

A responsive e-commerce demo based on the supplied APP FREE reference image.

## Tech stack
- Frontend: React + Vite
- Backend: Node.js + Express
- Authentication: JWT + bcrypt
- Storage: In-memory JavaScript arrays (NO DATABASE)

## Requirements
Install Node.js LTS (includes npm), then open this folder in VS Code.

## Run in VS Code

Open the VS Code terminal in the project root and run:

```bash
npm run install:all
npm install
npm run dev
```

Frontend: http://localhost:5173  
Backend API: http://localhost:5000/api/health

If you prefer separate terminals:
1. `cd server` → `npm install` → `npm run dev`
2. `cd client` → `npm install` → `npm run dev`

## Demo logins
| Role | Email | Password |
|---|---|---|
| Customer | user@appfree.in | user123 |
| Admin | admin@appfree.in | admin123 |
| Delivery partner | delivery@appfree.in | delivery123 |

## Included
- Product catalogue, search and category filtering
- Shopping cart and demo checkout
- Customer order history and tracking timeline
- Admin dashboard and add/remove product API foundation
- Delivery panel to update order status
- JWT-based login and registration
- Responsive mobile navigation

## Important notes
- No database is configured. Users, products and orders are held in server memory.
- Restarting the backend resets orders and newly registered users/products to the seed data.
- Payment methods are UI demos only. No real payment is collected.
- Live tracking is a visual demo; it does not use GPS or Socket.IO.
- For a production deployment, replace the demo secret, add validation/rate limiting, persistent storage, payment gateway and real delivery location updates.
