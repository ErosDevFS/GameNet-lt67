# GameNet 🎮

**A curated social network for gamers.** On GameNet, only video game companies can publish posts, so players get a clean, noise-free feed of news about the games, consoles and studios they actually care about — and can still like, comment and share.

▶️ **[Watch the demo video (5 min)](https://youtu.be/MBxjZEyE24c)**

<!-- Optional: add timestamps once you check the video, e.g.
**Jump to:** 0:00 Overview · 1:00 Gamer feed · 2:30 Company panel · 4:00 Admin panel
-->

---

## Why GameNet?

Traditional social networks get saturated: everyone posts, and the news you want gets buried. GameNet flips the model:

- **Companies publish** official news and updates.
- **Gamers follow, react and discuss**, without creating posts.

The result is a focused feed where every post is relevant.

## Features

### 🕹️ Gamers (users)
- Follow your favorite **games, consoles and video game companies**.
- Discover news related to what you follow.
- **Like, comment on and share** posts.
- See your **activity history**: every comment and like in one place.

### 🏢 Companies
- Dedicated **company panel** to **create posts**.
- Edit the **company profile**.

### 🛠️ Admin
- **Custom admin panel** with full access to users, companies and content.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React |
| Backend | Python, Flask (REST API) |
| Database | Relational database with SQLAlchemy ORM |
| Tooling | npm, Pipenv, Git/GitHub |

## Role-based access

GameNet has three roles, each with its own views and permissions:

| Role | Can do |
| --- | --- |
| Gamer | Follow games/consoles/companies, like, comment, share, view own activity |
| Company | Create posts, manage company profile |
| Admin | Manage the whole platform from a custom panel |

## Getting started

```bash
# Backend
pipenv install
cp .env.example .env        # set DATABASE_URL and other variables
pipenv run migrate
pipenv run upgrade
pipenv run start

# Frontend (in a second terminal)
npm install
npm run start
```

## About

Built **solo** by **Julian Sedano** as the final project of the Full Stack Web Developer program at [4Geeks Academy](https://4geeksacademy.com/) (2026), starting from the academy's React + Flask template.

- LinkedIn: [linkedin.com/in/julian-sedano](https://www.linkedin.com/in/julian-sedano/)
- GitHub: [github.com/ErosDevFS](https://github.com/ErosDevFS)
