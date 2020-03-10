# Django

## Reset migrations and database

```powershell
python manage.py migrate --fake api zero
```

Delete migrations files except `__init__.py`, then make migrations:

```powershell
del .\api\migrations\0*.py
python manage.py makemigrations
```

Delete and recreate database, then:

```sql
CREATE EXTENSION postgis;
CREATE schema geoshop authorization geoshop;
```