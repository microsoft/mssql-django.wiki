# Microsoft Entra ID authentication

pyodbc remains the default driver. The examples below use settings supported by both drivers. To use mssql-python for an alias, add `"python_driver": "mssql_python"` to its `OPTIONS`. Omit it or set it to `"pyodbc"` to use pyodbc.

mssql-python 1.15 validates `extra_params` against a strict allowlist and ignores the `driver` option. See [Selecting the database driver](https://github.com/microsoft/mssql-django#selecting-the-database-driver) before moving an existing connection from pyodbc.

## Service principal authentication

1. Create an app registration in Microsoft Entra ID, for example `AuthAPP`.
2. Copy its Application (client) ID.
3. Under Certificates & secrets, create a client secret.
4. Create the external database user and grant only the roles your application requires.

   ```sql
   CREATE USER [AuthAPP] FROM EXTERNAL PROVIDER;
   ```

5. In `settings.py`, set `Authentication=ActiveDirectoryServicePrincipal` in `extra_params`.

```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        "NAME": "default",
        "USER": "Application (client) ID",
        "PASSWORD": "Client secret",
        "HOST": "example.database.windows.net",
        "PORT": "1433",
        "OPTIONS": {
            "extra_params": "Authentication=ActiveDirectoryServicePrincipal",
        },
    },
}
```

## Interactive authentication

For pyodbc, interactive authentication is available only on Windows and should use the [latest Microsoft ODBC driver](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server). Check the [mssql-python authentication documentation](https://github.com/microsoft/mssql-python/wiki/Microsoft-Entra-ID-support) for its platform-specific requirements.

1. In `settings.py`, set `Authentication=ActiveDirectoryInteractive` in `extra_params`.
2. When the application connects, complete the interactive sign-in prompt.

```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        "NAME": "default",
        "USER": "user@example.com",
        "HOST": "example.database.windows.net",
        "PORT": "1433",
        "OPTIONS": {
            "extra_params": "Authentication=ActiveDirectoryInteractive",
        },
    },
}
```

## Managed identity

Set `Authentication=ActiveDirectoryMsi` in `extra_params`:

```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        "NAME": "your_db",
        "HOST": "database.windows.net",
        "PORT": "1433",
        "OPTIONS": {
            "extra_params": "Authentication=ActiveDirectoryMsi",
        },
    },
}
```

If the identity cannot create databases, create the test database manually and run tests with `--keepdb`.

If you receive `VIEW ANY COLUMN MASTER KEY DEFINITION permission denied in database`, grant the identity the required key-metadata permissions:

```sql
GRANT VIEW ANY COLUMN MASTER KEY DEFINITION TO [NameOfIdentity];
GRANT VIEW ANY COLUMN ENCRYPTION KEY DEFINITION TO [NameOfIdentity];
```

## Application-provided access token

Set Django's `TOKEN` connection setting to a Microsoft Entra ID access token. Do not set `USER`, `PASSWORD`, or `Authentication` for the same connection. Token acquisition and renewal remain the application's responsibility.

```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        "NAME": "your_db",
        "HOST": "example.database.windows.net",
        "PORT": "1433",
        "TOKEN": access_token,
        "OPTIONS": {
            # Optional: select mssql-python for this database alias.
            "python_driver": "mssql_python",
        },
    },
}
```