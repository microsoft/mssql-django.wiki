### 1. Will this project be open sourced?
It is! [https://github.com/microsoft/mssql-django](https://github.com/microsoft/mssql-django)

### 2. What versions of Django and SQL Server are supported?
* Supports Django 3.2, 4.0, 4.1, 4.2, 5.0, 5.1, 5.2, 6.0
* Supports Microsoft SQL Server 2016, 2017, 2019, 2022, 2025
* Supports Azure SQL Database and Azure SQL Managed Instance

### 3. Will this project work with Azure SQL DB?
Yes, this project is tested and works against Azure SQL DB.

### 4. Where do I submit feature requests or bug reports?
Issues should be opened under this GitHub repository.

### 5. Are there any limitations or known issues?
The following features are currently not supported:
* Altering a model field from or to Autofield at migration

For a full list of limitations, see the [README](https://github.com/microsoft/mssql-django#limitations).

### 6. What are the future plans for this project?
The following features and additions are planned:
* Continued support for new Django and SQL Server releases
* Community-driven improvements and bug fixes

### 7. Is there a release schedule or roadmap?
We generally follow Django major releases by providing updated mssql-django support shortly after each Django release.