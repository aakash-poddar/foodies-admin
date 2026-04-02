# Foodies Admin Panel

Admin panel for managing Foodies app data: add foods, list foods, delete foods, and track/update order status.

## Tech Stack

- React 19
- Vite 7
- React Router DOM
- Axios
- Bootstrap + Bootstrap Icons
- React Toastify

## Features

- Add new food with image upload
- View all foods in a table
- Delete food items
- View all customer orders
- Update order status
- Toast notifications for success/error feedback

## Project Structure

```text
src/
	assets/
	components/
		Menubar/
		Sidebar/
	pages/
		AddFood/
		ListFood/
		Orders/
	services/
		foodService.js
	App.jsx
	main.jsx
```

## Prerequisites

- Node.js 18+ (recommended)
- npm
- Foodies backend API running locally (default: http://localhost:8080)

## Installation

1. Install dependencies:

```bash
npm install
```

2. Start development server:

```bash
npm run dev
```

3. Open app in browser:

```text
http://localhost:5173
```

## Available Scripts

- `npm run dev` - Start Vite dev server
- `npm run build` - Build production bundle
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint

## API Endpoints Used

The app currently uses these backend endpoints:

- `POST /api/foods` - Add food (multipart form-data with image)
- `GET /api/foods` - Fetch all foods
- `DELETE /api/foods/:foodId` - Delete food
- `GET /api/orders/all` - Fetch all orders
- `PATCH /api/orders/status/:orderId?status=...` - Update order status

Base URLs are currently hardcoded in frontend files:

- `src/services/foodService.js`
- `src/pages/Orders/Orders.jsx`

If your backend runs on another host/port, update these URLs.

## Build for Production

```bash
npm run build
npm run preview
```

## Notes

- Ensure backend CORS is configured to allow the admin panel origin.
- Image upload requires backend support for multipart/form-data.
