# SWYNEX – Frontend Integration

**Task 3: Frontend Integration**  
Project: Queueless Campus Canteen Management System

This version keeps the supplied student and kitchen dashboard interface and connects the menu and order workflows to the Node.js/Express API and PostgreSQL database.

## Connected features

- Student menu is loaded from `GET /api/menu`.
- Student order placement uses `POST /api/orders`.
- Kitchen dashboard loads orders using `GET /api/orders`.
- Kitchen order status updates use `PATCH /api/orders/:token`.
- Kitchen menu availability uses `PATCH /api/menu/:id`.
- The interface shows connection and API error messages.

## Demonstration-only features

The backend supplied for Task 2 does not store pickup slots or payments. The existing pickup-slot selection and UPI demo screen are therefore retained as frontend demonstrations; they are not real reservations or real payments. Do not collect or enter real payment credentials. The staff PIN in this prototype is also a front-end demo gate, not production authentication.

## Project structure

```text
SWYNEX-Frontend-Integration/
├── README.md
├── .gitignore
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
└── backend/
    ├── .env.example
    ├── package.json
    ├── .gitignore
    ├── db/schema.sql
    └── src/
        ├── db.js
        ├── server.js
        └── routes/
            ├── menu.js
            └── orders.js
```

## Setup instructions

### 1. Configure PostgreSQL

1. Open pgAdmin and select the database `queueless_canteen`.
2. Open Query Tool.
3. Run `backend/db/schema.sql` only if the required tables do not already exist. If your Task 2 database already has `menu_items`, `orders`, and `order_items`, keep your existing data and do not drop the tables.
4. Make sure at least one menu item exists and is available. You can check with:

```sql
SELECT id, name, category, price_paise, is_available FROM menu_items;
```

### 2. Configure the backend

1. Open the `backend` folder in VS Code terminal:

```bash
cd backend
```

2. Install packages:

```bash
npm install
```

3. Copy `.env.example` to a new file named `.env`.
4. Update `DB_USER` and `DB_PASSWORD` with your PostgreSQL login details. Keep `.env` private; do not upload it to GitHub.
5. Start the API:

```bash
npm run dev
```

The API runs at `http://localhost:5000`.

### 3. Check the backend

Open these addresses in your browser:

- `http://localhost:5000/api/health`
- `http://localhost:5000/api/menu`
- `http://localhost:5000/api/orders`

The health endpoint should report that the database is connected. Menu and orders should return JSON.

### 4. Start the frontend

1. Keep the backend terminal running.
2. In VS Code, open the `frontend` folder.
3. Right-click `index.html` and choose **Open with Live Server**.
4. Choose the Student portal and check whether menu items appear from the database.
5. Place a test order using an available menu item. The backend calculates the order total from database prices.
6. Open the Kitchen dashboard (demo PIN: `1234`) and update the order status.

If Live Server is not installed, install the VS Code extension named **Live Server** or open the frontend using another local static web server.

## API routes used

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Check API and database connection |
| GET | `/api/menu` | Load menu items |
| PATCH | `/api/menu/:id` | Change menu availability |
| POST | `/api/orders` | Create an order |
| GET | `/api/orders` | Load kitchen orders |
| GET | `/api/orders/:token` | Get one order by token |
| PATCH | `/api/orders/:token` | Update order status |

The backend accepts order statuses `Placed`, `Preparing`, `Ready`, and `Collected`.

## Troubleshooting

- **Backend not connected:** confirm `npm run dev` is still running and check the terminal error.
- **Database connection failed:** verify PostgreSQL is running and `.env` has the correct database name, username, and password.
- **Menu is empty:** check that `menu_items` contains available rows.
- **Order not placed:** verify the menu item IDs in the database and ensure those items are marked available.
- **CORS or fetch error:** open the frontend through Live Server and keep the API at `http://localhost:5000`.

## Important

This is a local development integration. It is not deployed online. Do not describe the demo UPI screen as a real payment gateway, or the local pickup-slot interface as database-backed booking.

-----------------------------------------------

* Developed as a part of SWYNEX Technologies Internship - Task 3 *
