##### 備份
```
docker-compose exec postgres pg_dump -U postgres | gzip > 20190612.sql.gz
zcat 20190612.sql.gz | docker-compose exec -T postgres psql -U postgres
```

##### 清掉全部資料

使用`docker-compose exec pgsql psql -U postgres`，輸入
```
drop schema public cascade;
create schema public;
```

##### sqlite 2 pgsql
https://gist.github.com/sirodoht/f598d14e9644e2d3909629a41e3522ad

```
docker-compose exec gunicorn python manage.py dumpdata > data.json
docker-compose up --build -d
docker-compose exec -T gunicorn bash -c 'cat > data.json' < data.json 
docker-compose exec -T gunicorn python manage.py migrate
docker-compose exec -T gunicorn python manage.py shell
docker-compose exec gunicorn python manage.py loaddata data.json
```