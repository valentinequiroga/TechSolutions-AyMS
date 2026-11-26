# Tech Solutions – Service Management System

Web application for a consulting firm that manages clients, service plans, support tickets and a service catalog.  
Team project for **Systems Analysis & Methodology** at Escuela Da Vinci (Buenos Aires).

## Tech stack
- Python 3.12 + Flask
- SQLite
- Git (branch per user story + pull requests)
- Trello (Kanban board)

## Methodology
Built with **Scrum**:
- Product backlog with user stories (HU)
- Story point estimation and user story mapping
- Sprints with daily meetings, sprint review and retrospective

Before development, we modeled the system using **Modern Structured Analysis**: context diagram, data flow diagrams, entity-relationship diagram, state diagrams and use cases.

## Features
- Login and roles (admin / client)
- Client management
- Service plans and plan change requests
- Service catalog
- Support tickets and admin inbox
- Reports and activity log
- REST API endpoint (`GET /api/clientes`)

## My contribution
- Set up the project base: folder structure, Flask app configuration and database (`chore/base-proyecto`)
- **HU-01 – Sign up:** user registration with form validation
- **HU-02 – Log in:** user authentication with admin and client roles
- **HU-03 – Log out:** session closing
- **HU-05 – Hire a service:** clients can hire a service from the catalog

## How to run
1. `python -m venv venv` and activate it
2. `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and set a `SECRET_KEY`
4. `python app.py`
5. Open http://127.0.0.1:5000

## Team 
Brian Lopez · Franco Di Giovanni · Abril Gullotta · Aristides Azocar · Valentina Quiroga
