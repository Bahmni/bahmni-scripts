# Bahmni Standard 3.0.0 Database Backup Images
This directory contains the artifacts used to publish the OpenMRS database image `bahmni/openmrs-db:3.0.0-standard`.

### Changes done on OpenMRS Database
Use mysql:8.4 as the database image while starting up Bahmni.

The backup files in `openmrs/resources` (`openmrsdb_backup.sql.gz` and `configuration_checksums`) are a copy of the earlier standard backup in `demo/db-backups/2.0.0-standard/openmrs/resources` (the dump and checksums are identical). A new backup will be taken after the CIEL upgrade is done; at that point only the files in `openmrs/resources` need to be replaced, the Dockerfile and workflow stay the same.
