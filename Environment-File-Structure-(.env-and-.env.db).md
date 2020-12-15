The two required environment files for the website are simply named `.env`, and `.env.db`. Both should be placed in the `EOMF-Dockerized/` directory, alongside the `.git` and `docker-compose.yml` files.

Their structure looks like this:

**.env**
```
DJANGO_DEBUG=<0 or 1>
DJANGO_SECRET_KEY=<Random string of letters, numbers, and special characters>
DJANGO_ALLOWED_HOSTS=<The base URL you will be hosting from>
DJANGO_SETTINGS_MODULE=eomf.settings

SQL_ENGINE=django.contrib.gis.db.backends.postgis
SQL_HOST=db
SQL_DATABASE=<Database name>
SQL_USER=<Database user>
SQL_PASSWORD=<Database password>
SQL_PORT=5432

DATABASE=postgres
```

**.env.db**
```
POSTGRES_DBNAME=<Database name>
POSTGRES_USER=<Database user>
POSTGRES_PASSWORD=<Database password>
POSTGRES_MULTIPLE_EXTENSIONS=postgis,hstore,postgis_topology,postgis_raster,pgrouting
```