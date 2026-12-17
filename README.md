
# PHO ZIP Website

A Django-based website project for **PHO ZIP**, featuring restaurant information and food and drink menus.

## Website Preview

### Home
![PHO ZIP Homepage](screenshots/index.png)

### Day Menu
![PHO ZIP Day Menu](screenshots/daymenu.png)

### Night Menu
![PHO ZIP Night Menu](screenshots/nightmenu.png)

### Drink Menu
![PHO ZIP Drink Menu](screenshots/drinkmenu.png)

### Contact
![PHO ZIP Contact Page](screenshots/contact.png)

## Pages

- **Home** — Restaurant homepage
- **Day Menu** — Daytime food menu
- **Night Menu** — Evening food menu
- **Drink Menu** — Beverage menu
- **Contact** — Restaurant contact information

## Built With

- Python
- Django
- HTML
- CSS
- JavaScript
- SQLite

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/maedung/PHOZIP_WEBSITE.git
   ```

2. Navigate to the project directory:

   ```bash
   cd PHOZIP_WEBSITE
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the Django development server:

   ```bash
   python manage.py runserver
   ```

5. Open your browser and visit:

   ```text
   http://127.0.0.1:8000/
   ```

## Project Structure

```text
PHOZIP_WEBSITE/
├── PHO_ZIP/
├── apps/
│   └── PHO_ZIP_APP/
│       ├── static/
│       ├── templates/
│       ├── models.py
│       ├── views.py
│       └── urls.py
├── db.sqlite3
├── manage.py
├── requirements.txt
└── README.md
```
