# Late Show API

A Flask API for managing episodes, guests, and appearances on a late show.

## Setup

1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Set up the database: `flask db upgrade`
4. Seed the database: `python3 seed.py`
5. Run the app: `python3 app.py`

The API will run on `http://localhost:5555`.

## Models

- **Episode**: Has date and number.
- **Guest**: Has name and occupation.
- **Appearance**: Links Episode and Guest with a rating (1-5).

Relationships:
- Episode has many Guests through Appearances.
- Guest has many Episodes through Appearances.
- Appearance belongs to Episode and Guest, with cascade deletes.

## Routes

- `GET /episodes`: List all episodes.
- `GET /episodes/<id>`: Get episode with appearances, or 404 if not found.
- `GET /guests`: List all guests.
- `POST /appearances`: Create a new appearance. Requires `rating`, `episode_id`, `guest_id`. Returns appearance data or validation errors.

## Testing

Use the provided Postman collection to test the endpoints.