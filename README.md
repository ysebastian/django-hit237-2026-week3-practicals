# Django Blog Application

A simple Django blog application created for **HIT237 - Week 3 Practicals**, demonstrating basic Django concepts including models, views, templates, and the admin interface.

## Overview

This project implements a minimal blog system where users can view individual blog posts. It serves as a foundation for learning Django fundamentals and can be extended with listing views, post creation/editing functionality, and user authentication.

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Clone the repository** (if not already cloned):
   ```bash
   git clone <repository-url>
   cd django-hit237-2026-week3-practicals
   ```

2. **Create and activate a virtual environment**:
   ```bash
   # On Windows
   python -m venv env_django
   env_django\Scripts\activate
   
   # On macOS/Linux
   python -m venv env_django
   source env_django/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install Django==6.0.2 sqlparse asgiref tzdata
   ```

4. **Apply database migrations**:
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser for the admin interface** (optional):
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**:
   ```bash
   python manage.py runserver
   ```
   The application will be accessible at `http://localhost:8000/`

## Usage

### Admin Interface
- Navigate to `http://localhost:8000/admin/`
- Log in with your superuser credentials
- Create new posts with a title, content, and publication date

### View a Post
- Access individual posts at `http://localhost:8000/posts/<id>/` where `<id>` is the post's primary key
- Example: `http://localhost:8000/posts/1/` displays the first post

## Project Structure

```
├── blog_app/              # Main Django application
│   ├── models.py         # Post model definition
│   ├── views.py          # post_details view
│   ├── urls.py           # URL routing for blog_app
│   ├── admin.py          # Admin interface configuration
│   └── templates/        # App-specific templates
├── project_blog/         # Django project configuration
│   ├── settings.py       # Project settings
│   ├── urls.py          # Main URL routing
│   └── wsgi.py          # WSGI configuration
├── templates/           # Shared templates
│   └── base.html        # Base template with navigation
├── manage.py            # Django management script
└── db.sqlite3           # SQLite database (created after migration)
```

## Models

### Post
- **title** (CharField, max 200 characters) - The post title
- **content** (TextField) - The post body text
- **published_date** (DateTimeField) - When the post was published

## Future Improvements

- Create a view to list all blog posts
- Add post creation, editing, and deletion functionality
- Implement user authentication for post management
- Add search and filtering capabilities
- Implement pagination for post lists
- Add comments or reactions to posts

## License

This project is part of the HIT237 course curriculum.
