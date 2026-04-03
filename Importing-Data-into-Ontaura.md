There are a number of ways to import data.
To store time-series data you will need to have defined a Data Store to hold the values for your data.

1. **Via custom script using the REST api interface**
Create a new script to process your input data. If you specify a script type of DATA it will enable the Ontaura portal to list your script for manual uploading as well as external systems to query the available scripts to find data import gateways.
The DATA scripts will receive the data to process in a string called dataPayload.  Your script can then process this as required and insert records into the relevant data store.  Example data import scripts for CSV and JSON are included in the repository.

