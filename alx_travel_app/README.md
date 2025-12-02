# ALX Travel App – 0x01

This iteration of the **ALX Travel App** adds fully functional API endpoints for **Listings** and **Bookings**
using **Django REST Framework** along with interactive API documentation powered by **Swagger (drf-yasg)**.

The project is based on the 0x00 version (models, serializers, and seed command) and extends it with
`ModelViewSet`-based CRUD APIs and browsable documentation.

---

## Features

- **Listings API**: Full CRUD for `Listing` objects via a `ModelViewSet`
- **Bookings API**: Full CRUD for `Booking` objects via a `ModelViewSet`
- **Router-based URLs**: Endpoints exposed under the `/api/` prefix using `DefaultRouter`
- **Swagger UI**: Interactive API docs available via `drf_yasg`
- **Re-usable app structure**: All API views and URLs live in the `listings` app

---

## Project Structure (0x01)

```bash
alx_travel_app/
├── manage.py
├── db.sqlite3
├── listings/
│   ├── models.py           # Models for Listing, Booking, Review
│   ├── serializers.py      # Serializers for Listing, Booking, Review
│   ├── views.py            # ModelViewSets for Listing, Booking (and Review)
│   ├── urls.py             # Router-based API routes under /api/
│   └── management/
│       └── commands/
│           └── seed.py     # Command to seed the database
└── alx_travel_app/
    ├── settings.py         # Django settings (DRF and drf_yasg configured)
    ├── urls.py             # Project URLs (includes listings URLs and Swagger)
    └── ...
```

---

## API Endpoints

Base URL when running locally: `http://127.0.0.1:8000/`

All core endpoints are exposed under the `/api/` prefix via a DRF `DefaultRouter`:

- **Listings**
  - `GET /api/listings/` – List all listings
  - `POST /api/listings/` – Create a listing
  - `GET /api/listings/{id}/` – Retrieve a single listing
  - `PUT /api/listings/{id}/` – Update a listing
  - `PATCH /api/listings/{id}/` – Partially update a listing
  - `DELETE /api/listings/{id}/` – Delete a listing

- **Bookings**
  - `GET /api/bookings/` – List all bookings
  - `POST /api/bookings/` – Create a booking
  - `GET /api/bookings/{id}/` – Retrieve a single booking
  - `PUT /api/bookings/{id}/` – Update a booking
  - `PATCH /api/bookings/{id}/` – Partially update a booking
  - `DELETE /api/bookings/{id}/` – Delete a booking

> Note: A `ReviewViewSet` is also available and registered on `/api/reviews/` following the same CRUD pattern.

---

## 📘 Swagger / API Documentation

Swagger UI is provided using **drf_yasg** and is already wired up in the project `urls.py`:

- Swagger UI: `GET /swagger/`

From this page you can:

- Browse all available endpoints (listings, bookings, reviews)
- Inspect request/response schemas

---

## ▶️ Running the Project

From the `alx_travel_app` directory:

```bash
python manage.py runserver
```

Then open:

- API root and endpoints (via DRF router): `http://127.0.0.1:8000/api/`
- Swagger UI: `http://127.0.0.1:8000/swagger/`

---

## ✅ Quick Manual Testing (with curl or Postman)

- **List all listings**

```bash
curl http://127.0.0.1:8000/api/listings/
```

- **Create a booking (example)**

```bash
curl -X POST http://127.0.0.1:8000/api/bookings/ \
     -H "Content-Type: application/json" \
     -d '{ "listing": 1, "guest": 1, "check_in": "2025-12-10", "check_out": "2025-12-15", "number_of_guests": 2 }'
```

You can also use **Postman** to exercise all CRUD operations on `/api/listings/` and `/api/bookings/`.

---

## 📝 Notes

- This 0x01 task focuses specifically on **API viewsets**, **router-based URLs**, and **Swagger documentation**.
- The underlying models, serializers, and seed command come from the previous 0x00 iteration.