# Inspecting a database schema

Use `--schema` to select the schema inspected by `inspectdb`. The default is `dbo`.

```console
python manage.py inspectdb --schema "your_schema"
```

mssql-django 2.0 correctly handles schema names containing single quotes, for example:

```console
python manage.py inspectdb --schema "O'Brien"
```

Add `mssql` to `INSTALLED_APPS`:

```python
INSTALLED_APPS = (
    ...
    "mssql",
)
```