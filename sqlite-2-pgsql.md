```
docker-compose exec gunicorn python manage.py dumpdata > data.txt
docker-compose up --build -d
docker-compose exec postgres pg_dump -U postgres | gzip > 20190612.sql.gz
zcat 20190612.sql.gz | docker-compose exec -T postgres psql -U postgres
```