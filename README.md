# Book Club API

The backend for my 2022 capstone at Nashville Software School: an app for organizing book club meetings. The frontend is in [bookclub-client](https://github.com/jackiebgregory/bookclub-client).

Readers can register and log in, create meetings (date, time, place and book), join or leave meetings, add books to the club's list, and see their own profile and book picks.

**Built with:** Python, Django, Django REST Framework, token authentication, SQLite

## Run it locally

```bash
pipenv install
pipenv shell
python manage.py migrate
python manage.py loaddata users tokens readers books meetings
python manage.py runserver
```

The API runs at http://localhost:8000.

## What I'd do differently now

I built this in about three weeks at the end of bootcamp. Looking back as a working engineer:

- **Tests.** There aren't any. I'd add API tests for each endpoint, especially login and permissions.
- **Permissions.** Any logged-in reader can edit or delete any meeting. Only a meeting's organizer should be able to.
- **A bug.** Updating a meeting never changes its organizer, because the code sets the wrong field.
- **Data model.** A club is just a name on each meeting. A real `Club` model would let one club hold many meetings and members.
- **Configuration.** `DEBUG` is on and settings are hard-coded. I'd move them to environment variables so the app could be deployed.
