# Database

The data that supplies this app lives in a PostgreSQL database hosted on AWS. This choice was made primarily because of the geographic nature of the data. The PostGIS extension allows for geographic computations to be kept close to the data and, in combination with the `sf` R package lets data be imported into the app with all geographic information intact.

## Updates

This data is updated weekly (on Sundays) by a cron job on an EC2 instance within the same VPC as the database. Because of the way 311 data is updated by DOITT, the entire year's data is re-downloaded and re-inserted into the database. This is clearly not ideal, but is working for now.

# App

The app is implemented as an R package. This was done to make easy use of CI tools like Travis and to allow for the eventual inclusion of unit tests. Modules used by the app are implemented as functions exported by the package. The main app and all supporting files live in the `inst/` directory and are accessed by deployment code using `system.file()` calls.

Several environment variables containing AWS and shinyapps.io credentials are necessary to run and deploy this application.