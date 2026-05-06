## Maharshi Food Place - Full Stack

### Backend Setup

1. Install dependencies:
	 - `npm install`
2. Start backend only:
	 - `npm run server`
3. Start full stack:
	 - `npm run dev`

### Optional Environment Variables

- `PORT` (default: `5000`)
- `FRONTEND_URL` (default: `http://127.0.0.1:5173`)
- `JWT_SECRET` (default dev fallback is set; provide your own in production)
- `TOKEN_EXPIRY` (default: `7d`)
- `CORS_ORIGIN` (default: allow all)

### API Endpoints

#### Health
- `GET /api/health`

#### Auth
- `POST /api/auth/register`
	- body: `{ "name": "...", "email": "...", "password": "..." }`
- `POST /api/auth/login`
	- body: `{ "email": "...", "password": "..." }`
- `GET /api/auth/me` (Bearer token required)

#### Menu
- `GET /api/menu`
- `GET /api/menu/categories`

#### Orders
- `POST /api/orders` (Bearer token required)
	- body: `{ "items": [{ "menuItemId": "m-1", "quantity": 2 }] }`
- `GET /api/orders/my` (Bearer token required)

#### Contact & Reservation
- `POST /api/contact`
	- body: `{ "name": "...", "email": "...", "message": "..." }`
- `POST /api/reservations`
	- body: `{ "name": "...", "phone": "...", "date": "...", "time": "...", "guests": 2, "notes": "..." }`

#### Basic Admin Summary
- `GET /api/admin/summary`
- `GET /api/admin/data-locations`

### Where Data Is Stored

Backend records are persisted in JSON files:

- `data/users.json`
- `data/orders.json`
- `data/contacts.json`
- `data/reservations.json`

You can open these files directly in VS Code to inspect saved records.
 
# MaharshiFoodPlace
