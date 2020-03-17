# Django

## Reset migrations and database

```powershell
python manage.py migrate --fake api zero
..\scripts\create_db.ps1
```

Delete migrations files except `__init__.py`, then make migrations and migrate:

```powershell
del .\api\migrations\0*.py
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser --email admin@example.com --username admin
```

## Translations

Make messages
```
django-admin makemessages -l fr
```

## Reset sequences

```sql
SELECT SETVAL('geoshop.auth_group_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.auth_group;
SELECT SETVAL('geoshop.auth_group_permissions_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.auth_group_permissions;
SELECT SETVAL('geoshop.auth_permission_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.auth_permission;
SELECT SETVAL('geoshop.auth_user_groups_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.auth_user_groups;
SELECT SETVAL('geoshop.auth_user_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.auth_user;
SELECT SETVAL('geoshop.auth_user_user_permissions_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.auth_user_user_permissions;
SELECT SETVAL('geoshop.copyright_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.copyright;
SELECT SETVAL('geoshop.django_admin_log_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.django_admin_log;
SELECT SETVAL('geoshop.django_content_type_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.django_content_type;
SELECT SETVAL('geoshop.django_migrations_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.django_migrations;
SELECT SETVAL('geoshop.document_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.document;
SELECT SETVAL('geoshop.format_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.format;
SELECT SETVAL('geoshop.metadata_contact_persons_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.metadata_contact_persons;
SELECT SETVAL('geoshop.metadata_documents_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.metadata_documents;
SELECT SETVAL('geoshop.metadata_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.metadata;
SELECT SETVAL('geoshop.metadata_validations_needed_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.metadata_validations_needed;
SELECT SETVAL('geoshop.order_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop."order";
SELECT SETVAL('geoshop.order_item_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.order_item;
SELECT SETVAL('geoshop.order_type_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.order_type;
SELECT SETVAL('geoshop.pricing_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.pricing;
SELECT SETVAL('geoshop.product_field_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.product_field;
SELECT SETVAL('geoshop.product_id_seq', COALESCE(MAX(id), 1) ) FROM geoshop.product;
```