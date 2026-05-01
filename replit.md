# Programadores para la Paz - Semana 2 Día 5

## Project Overview
An educational static web project for the "Programadores para la Paz" program. It contains a community participation web form ("Formulario Participa") built with plain HTML5 and CSS3, focused on accessibility, clear language, and data minimization.

## Project Structure
- `semana2/` — Main activity files
  - `index.html` — The participation web form
  - `styles.css` — Form styling
  - `checklist-accesibilidad.txt` — Accessibility checklist
  - `reflexion-verificacion.txt` — Reflection document on information verification
- `instrucciones/` — Student activity instructions
  - `guia-practica-semana2-dia5.txt` — Practical guide for the activity
- `README.md` — Project description and Git workflow instructions

## Tech Stack
- **Frontend**: Plain HTML5 and CSS3 (no frameworks, no build tools)
- **Server (dev)**: Python's built-in HTTP server on port 5000

## Running the Project
The workflow "Start application" serves the `semana2/` directory:
```
python3 -m http.server 5000 --directory semana2 --bind 0.0.0.0
```

## Deployment
Configured as a **static** deployment with `publicDir: "semana2"`.
