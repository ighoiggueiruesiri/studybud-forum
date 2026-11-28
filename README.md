# StudyBud Forum

A community discussion platform built with Django. People create **topic-based rooms**, join conversations and follow recent activity.

## Features

- Sign up, login and logout with a custom user model
- Create, edit and delete rooms, each tagged with a topic
- Post and delete messages in a room
- Browse topics and recent activity
- User profiles with editable details
- Read-only **REST API** for rooms (`/api/rooms/`, `/api/room/<id>/`)

## Data model

`User` · `Topic` · `Room` · `Message`

## Stack

Python · Django · Django REST Framework · HTML/CSS templates

## Run it locally

```bash
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install django djangorestframework django-cors-headers pillow
python manage.py migrate
python manage.py runserver
```

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
