# Blogger

A full-stack blogging application built with **Django**, backed by **PostgreSQL** data storage.

## Capabilities & Architecture

* **User & Profile Management (`users`)**
  * Handles account registration, authentication, and password reset workflows.
  * Manages user profile records and profile imagery under `media/` with a default avatar fallback.
* **Publishing & Engagement (`blog`)**
  * Supports authoring and browsing blog posts alongside interactive likes and comments.
  * Exposes administrative management capabilities through Django admin.
* **Prompt-Driven Agentic Blog Generation**
  * Generates blog content from user prompts through an agentic workflow integrated into the application.
* **Data & Media Layer (`blogger_project`, `media`)**
  * Uses PostgreSQL as the primary relational data store for users, profiles, posts, likes, and comments.
  * Separates application configuration (`blogger_project`), domain apps (`blog`, `users`), and user/default media files (`media/`).