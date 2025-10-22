# VishGuard
A Vishing Analyzer App


### Flake8
Run it through Docker Compose
`docker compose run --rm app sh -c "flake8"`

### Create Django Project
`docker compose run --rm app sh -c "django-admin startproject app ."`

### To start our services
`docker compose up`

### Test
`docker compose run --rm app sh -c "python manage.py test"`

### PostgreSQL command to authenticate user:
`psql -U myuser -d mydb`

### PostgreSQL command to show tables
`\dt`
