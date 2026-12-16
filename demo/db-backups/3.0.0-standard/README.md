# Bahmni Standard 3.0.0 Database Backup Images
This directory contains the artifacts used to publish the OpenMRS database image `bahmni/openmrs-db:3.0.0-standard`.

### Changes done on OpenMRS Database
Use mysql:8.4 as the database image while starting up Bahmni.

The image reuses the existing backup files from `demo/db-backups/2.0.0-standard/openmrs/resources` (the dump and checksums are identical to the earlier standard backups). A new backup will be taken after the CIEL upgrade is done.
