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

## Deployment

The repository includes a Render Blueprint (`render.yaml`) and build script (`build.sh`). The app is deployed on Render, with Neon PostgreSQL and Cloudinary for persistent data and media.
