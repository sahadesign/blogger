# Blogger

**A full-stack blogging platform for publishing ideas and engaging with a community.**

[Live demo](https://blogger-i55p.onrender.com)

Blogger lets people create accounts, publish articles, and interact with posts. It is built with Django and PostgreSQL, and deployed as a production-configured web app.

## Features

- **Accounts and profiles** — Register, log in, manage a profile, and upload a profile image.
- **Post publishing** — Create, edit, delete, and browse articles, with author-specific post pages.
- **Community interaction** — Like posts and add comments.
- **Content administration** — Manage site content through Django Admin.
- **Persistent media and data** — PostgreSQL stores application data; Cloudinary stores uploaded profile images.

## Built with

Python · Django · PostgreSQL · Cloudinary · WhiteNoise · Render

## Run locally

1. Install dependencies: `pip install -r requirements.txt`
2. Configure the environment variables `SECRET_KEY` and `DATABASE_URL` for a PostgreSQL database. Set `DEBUG=True` for local development. Set `CLOUDINARY_URL` to enable persistent image uploads; without it, uploads use local storage.
3. Run migrations: `python manage.py migrate`
4. Start the app: `python manage.py runserver`

## Deployment

The repository includes a Render Blueprint (`render.yaml`) and build script (`build.sh`). The app is deployed on Render, with Neon PostgreSQL and Cloudinary for persistent data and media.

> **Note:** Password reset is temporarily unavailable while email delivery is not configured.
