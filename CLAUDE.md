# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Django 4.2.14 web application configured to run with Docker and MySQL. The project follows Django's standard structure with a `config` module for settings and a containerized development environment.

## Development Commands

### Docker Environment
```bash
# Start all services (database and web server)
docker-compose up

# Start services in background
docker-compose up -d

# Stop services
docker-compose down

# Rebuild containers (after requirements changes)
docker-compose build

# View logs
docker-compose logs -f web
docker-compose logs -f db
```

### Django Management (within container)
```bash
# Access web container shell
docker exec -it msquare_web bash

# Run migrations
docker exec msquare_web python manage.py migrate

# Create superuser
docker exec msquare_web python manage.py createsuperuser

# Create new Django app
docker exec msquare_web python manage.py startapp <app_name>

# Run Django shell
docker exec msquare_web python manage.py shell

# Collect static files
docker exec msquare_web python manage.py collectstatic
```

### Direct Development (without Docker)
```bash
# From the code/ directory
cd code/

# Run development server
python manage.py runserver

# Run migrations
python manage.py migrate

# Create migrations for model changes
python manage.py makemigrations
```

## Architecture

### Directory Structure
- `/code/` - Django application root (mounted in Docker container)
  - `config/` - Project configuration module
    - `settings.py` - Django settings (currently using SQLite for development)
    - `urls.py` - Root URL configuration
    - `wsgi.py` - WSGI application
    - `asgi.py` - ASGI application
  - `manage.py` - Django management script
  - `db.sqlite3` - SQLite database (development)

### Docker Setup
- **MySQL Database**: Runs on port 3306 with database `msquare`
  - Root password: `rootpassword`
  - User: `msquare` / Password: `userpassword`
- **Web Application**: Django development server on port 8000
- Volume mount: `./code` directory is mounted to `/code` in container

### Key Configuration Notes
- Settings module: `config.settings`
- Currently configured for development (`DEBUG=True`)
- Database: SQLite in development (despite MySQL container available)
- No custom Django apps installed yet - only default Django apps
- Static files URL: `/static/`
- Admin interface available at `/admin/`

## Important Considerations

- When creating new Django apps, place them in the `code/` directory and add to `INSTALLED_APPS` in `config/settings.py`
- The Docker setup includes MySQL but settings.py currently uses SQLite - update `DATABASES` in settings.py to connect to MySQL container if needed
- Static files from Django admin and third-party packages are collected in `src/staticfiles/`
- The project uses Gunicorn for production deployment (see requirements.txt)