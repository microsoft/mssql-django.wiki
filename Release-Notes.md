This page includes release notes for the mssql-django project. Each release note will tell you what's been added, updated or fixed.  It will also describe any backwards-incompatible changes made in that version.

***
# mssql-django 1.1 Release Notes
## Added:
* Added core support for Django 4.0
* Added ActiveDirectoryMsi authentication

## Fixed Issues:
* Fixed bulk_update issue when exceeding limit for number of parameters

# mssql-django 1.0 Release Notes

## Added:
* Added Django 3.2 support
* Added RegEx Support through pypi.org packaging
* Added JSONField support
* Added automated pipeline testing configuration files
* Updated the custom test runner to skip unsupported tests

## Updated:
* Reverted repository license to BSD-3 to be consistent with historical predecessors

## Fixed Issues:
* Fixed a number of test suite failures
* Resolved Issue #7 by using a temp table when 2100 parameter limitation exceeded