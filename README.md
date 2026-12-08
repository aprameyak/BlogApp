# BlogApp

A blog application built with Django using the MVC pattern.

## Overview

BlogApp lets users read blog posts and leave comments through a structured Django interface. Posts and comments are managed from the built-in Django admin.

## Features

- Create, edit and delete blog posts
- Comment system on posts
- Django admin interface for managing content
- Slug-based URLs for posts

## Tech Stack

- **Language:** Python
- **Framework:** Django
- **Tools:** Django templates and CSS

## Architecture

A standard Django project in `blogtutorial/` with one app, `blog`. Models and migrations define posts and comments, `views.py` and `urls.py` route requests, and the templates `base.html`, `frontpage.html` and `post_detail.html` render the pages.

## Getting Started

### Prerequisites

- Python 3 and pip
- Django

### Installation

```sh
git clone https://github.com/aprameyak/BlogApp.git
cd BlogApp
pip install django
cd blogtutorial
python manage.py migrate
```

### Usage

```sh
python manage.py runserver
```

Open http://127.0.0.1:8000. Create an admin user with `python manage.py createsuperuser` to manage posts at `/admin`.

## License

MIT. See [LICENSE](LICENSE).
