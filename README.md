# Blog API — Django REST Framework

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000)
![License](https://img.shields.io/badge/license-MIT-green)

A REST API for a blog, built with Django and Django REST Framework using generic class-based views.
It manages posts and comments and serves as a compact reference for idiomatic DRF code.

## Features

- CRUD on **posts** and **comments**
- Comments for a given post
- Most recent posts endpoint
- Browsable API with session login (`/api-auth/`)

## Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/` | API home |
| `GET` `POST` | `/api/posts/` | List / create posts |
| `GET` `PUT` `PATCH` `DELETE` | `/api/post/{id}/` | Retrieve / update / delete a post |
| `GET` `POST` | `/api/comments/` | List / create comments |
| `GET` `PUT` `PATCH` `DELETE` | `/api/comment/{id}/` | Retrieve / update / delete a comment |
| `GET` | `/api/post/{id}/comments/` | Comments of a post |
| `GET` | `/api/recent/` | Most recent posts |
| — | `/api-auth/login/` | Browsable-API login |
| — | `/admin/` | Django admin |

## Getting started

```bash
git clone https://github.com/DestinBir/Django_Rest_Framework.git
cd Django_Rest_Framework
python -m venv env && source env/bin/activate     # Windows: env\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/api/posts/ in your browser.

### Example

```http
POST /api/posts/
Content-Type: application/json

{
  "title": "My first post",
  "content": "Hello, world!"
}
```

## Tests

```bash
python manage.py test
```

## License

[MIT](LICENSE) © Destin Biringanine
