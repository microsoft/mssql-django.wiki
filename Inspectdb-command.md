Inspectdb command now supports multiple schemas, use `--schema` to specify your schema to inpsect. 
```
python manage.py inspectdb --schema "your_schema"
```
Remember to add `mssql` to `INSTALLED_APPS`
```
INSTALLED_APPS = (
    ...
    'mssql',
)

```