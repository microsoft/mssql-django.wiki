# Always Encrypted

> **Driver requirement:** These Always Encrypted configurations require pyodbc. mssql-python 1.15 rejects the `ColumnEncryption` connection-string option. Omit `python_driver` or set it to `"pyodbc"` for these database aliases.

## Windows certificate store (Windows only)

- [Documentation on configuring Always Encrypted on SQL Server using Windows certificate store](https://learn.microsoft.com/sql/relational-databases/security/encryption/always-encrypted-database-engine#getting-started-with-always-encrypted)
- [Documentation on configuring Always Encrypted on Azure SQL using Windows certificate store](https://learn.microsoft.com/azure/azure-sql/database/always-encrypted-certificate-store-configure). You can follow up to "Create a client application that works with the encrypted data", skip the "Create a table" step, and let Django create the tables by running `python manage.py migrate`.


After encrypting the columns change `settings.py` to enable decryption. Put `"extra_params": "ColumnEncryption=Enabled;"` in the `OPTIONS` dictionary in the `DATABASES` dictionary in `settings.py` e.g.:
```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        ...
        "OPTIONS": {
          ...
          "extra_params": "ColumnEncryption=Enabled;"
        },
    },
}
```

## Client ID/secret
[Documentation on how to configure Always Encrypted using Azure Key Vault](https://learn.microsoft.com/azure/azure-sql/database/always-encrypted-azure-key-vault-configure?tabs=azure-powershell). You can follow up to "Create a client application that works with the encrypted data", skip the "Create a table" step, and let Django create the tables by running `python manage.py migrate`.

If the Always Encrypted wizard doesn't work you can manually add the Key Vault by right clicking **Columns Master Keys** folder found under the **Security > Always Encrypted Keys** in SSMS

<img width="237" alt="AEAddKeyVault" src="https://user-images.githubusercontent.com/59151084/157137060-4a7e2181-5826-4e4c-8a4c-d6ba1f23c4a4.png">

and selecting **New Column Master Key ...**, changing **Key store** to Azure Key Vault and selecting the key to use. If you do it this way choose the key you added in the **Select column master key** dropdown instead of choosing Auto generate column master key in the **Master Key Configuration** section.


After encrypting the columns change `settings.py` to enable decryption. Put `"extra_params": "ColumnEncryption=Enabled;KeyStoreAuthentication=KeyVaultClientSecret;KeyStorePrincipalId=XXXXX;KeyStoreSecret=YYYYY"` where XXXXX and YYYYY are the **Application (client) ID** and **Client secret value** in the `OPTIONS` dictionary in the `DATABASES` dictionary in `settings.py` e.g.:
```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        ...
        "OPTIONS": {
          ...
          # Replace XXXXX and YYYYY with Application (client) ID and Client secret value respectively
          "extra_params": "ColumnEncryption=Enabled;KeyStoreAuthentication=KeyVaultClientSecret;KeyStorePrincipalId=XXXXX;KeyStoreSecret=YYYYY"
        },
    },
}
```

## Managed Identity
Follow the [Microsoft documentation on how to configure Always Encrypted using Azure Key Vault](https://learn.microsoft.com/azure/azure-sql/database/always-encrypted-azure-key-vault-configure?tabs=azure-powershell) to create a key vault and set up the encrypted columns. You can follow up to "Create a client application that works with the encrypted data", skip the "Create a table" step, and let Django create the tables by running `python manage.py migrate`.
On the VM, download the [Microsoft ODBC Driver for SQL Server](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server).

### System-Assigned
Follow the Microsoft docs on setting up [system-assigned managed identity to access Azure SQL](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/tutorial-windows-vm-access-sql) up to the "Access data" section.
Grant the identity the required database permissions, replacing `VMNAME` with the name of the VM:

```sql
GRANT VIEW ANY COLUMN MASTER KEY DEFINITION TO [VMNAME];
GRANT VIEW ANY COLUMN ENCRYPTION KEY DEFINITION TO [VMNAME];
```

Grant the VM access to the key vault by following the [managed identity guidance](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/tutorial-windows-vm-access-nonaad#grant-access). Grant only the permissions listed in the [Always Encrypted with Azure Key Vault guidance](https://learn.microsoft.com/azure/azure-sql/database/always-encrypted-azure-key-vault-configure?tabs=azure-powershell#create-a-key-vault-to-store-your-keys).
Then in the `DATABASES` dictionary in `settings.py` add `"extra_params": ColumnEncryption=Enabled;KeyStoreAuthentication=KeyVaultManagedIdentity` in the `OPTIONS` dictionary e.g.:
```python
"default": {
    "ENGINE": "mssql",
    ...
    "OPTIONS": {
        ...
        "extra_params": "ColumnEncryption=Enabled;KeyStoreAuthentication=KeyVaultManagedIdentity",
    },
},
```

### User-Assigned
Create a managed identity and assign it to a VM by following the [Microsoft documentation](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/qs-configure-portal-windows-vm#user-assigned-managed-identity).
Then follow the Microsoft docs on setting up [system-assigned managed identity to access Azure SQL](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/tutorial-windows-vm-access-sql) up to the "Access data" section, replacing `VMName` with the managed identity name.
Grant the identity the required database permissions, replacing `NameOfIdentity` with the managed identity name:

```sql
GRANT VIEW ANY COLUMN MASTER KEY DEFINITION TO [NameOfIdentity];
GRANT VIEW ANY COLUMN ENCRYPTION KEY DEFINITION TO [NameOfIdentity];
```

Grant the VM access to the key vault by following the [managed identity guidance](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/tutorial-windows-vm-access-nonaad#grant-access). Grant only the permissions listed in the [Always Encrypted with Azure Key Vault guidance](https://learn.microsoft.com/azure/azure-sql/database/always-encrypted-azure-key-vault-configure?tabs=azure-powershell#create-a-key-vault-to-store-your-keys).
Then in the `DATABASES` dictionary in `settings.py` add `"extra_params": ColumnEncryption=Enabled;KeyStoreAuthentication=KeyVaultManagedIdentity;KeyStorePrincipalId=XXXXX` where XXXXX is the principal id of the managed identity in the `OPTIONS` dictionary e.g.:
```python
"default": {
    "ENGINE": "mssql",
    ...
    "OPTIONS": {
        ...
        # Replace the XXXXX with the user-assigned managed identity's principal id
        "extra_params": "ColumnEncryption=Enabled;KeyStoreAuthentication=KeyVaultManagedIdentity;KeyStorePrincipalId=XXXXX",
    },
},
```

## Other Azure Key Vault authentication methods

Microsoft ODBC Driver 17.8 and newer also support Azure Key Vault authentication with a Microsoft Entra username and password (`KeyVaultPassword`) or an interactive sign-in (`KeyVaultInteractive`). Follow the current [ODBC Always Encrypted authentication guidance](https://learn.microsoft.com/sql/connect/odbc/using-always-encrypted-with-the-odbc-driver#using-the-azure-key-vault-provider) for their required connection parameters. These configurations remain pyodbc-only in mssql-django 2.0.
