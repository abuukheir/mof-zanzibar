# MOF Zanzibar

A modern web application for the Ministry of Finance - Zanzibar.

## Project Structure

```
.
├── core/                  # Django core app
├── frontend/              # Vue 3 frontend
│   ├── public/            # Static files
│   └── src/               # Source files
│       ├── assets/        # Static assets
│       ├── components/    # Vue components
│       ├── composables/   # Vue composables
│       ├── router/        # Vue Router configuration
│       ├── services/      # API services
│       ├── stores/        # State management
│       ├── types/         # TypeScript type definitions
│       ├── utils/         # Utility functions
│       └── views/         # Vue views/pages
├── mofzanzibar/           # Django project settings
└── publications/          # Publications app
```

## Prerequisites

- Node.js 16+ and npm/yarn
- Python 3.9+
- PostgreSQL (for production)

## Setup Instructions

### Backend Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root with the following variables:
   ```
   DEBUG=True
   SECRET_KEY=your-secret-key
   DATABASE_URL=sqlite:///db.sqlite3  # For development
   ```

4. Run migrations:
   ```bash
   python manage.py migrate
   ```

5. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install Node.js dependencies:
   ```bash
   npm install
   ```

## Development

### Running the Backend

```bash
# In the project root
python manage.py runserver
```

### Running the Frontend

```bash
# In the frontend directory
npm run dev
```

The frontend will be available at `http://localhost:5173`
The backend API will be available at `http://localhost:8000/api/`

## Production Deployment

1. Set up environment variables for production in `.env`:
   ```
   DEBUG=False
   SECRET_KEY=your-production-secret-key
   DATABASE_URL=postgres://user:password@localhost:5432/dbname
   ALLOWED_HOSTS=.yourdomain.com
   ```

2. Build the frontend:
   ```bash
   cd frontend
   npm run build
   ```

3. Collect static files:
   ```bash
   python manage.py collectstatic --noinput
   ```

4. Set up a production WSGI server (e.g., Gunicorn with Nginx)

## Testing

### Backend Tests
```bash
python manage.py test
```

### Frontend Tests
```bash
cd frontend
npm run test:unit
```

## Contributing

1. Create a new branch for your feature
2. Make your changes
3. Write tests for your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.
# mof-zanzibar
