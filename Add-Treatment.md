# Add Treatment #

## Overview ##
The _AddTreatmentActivity_ first displays a form in which the user can enter information about his new _Treatment_. This Activity checks the data before sending a POST Request to the REST Service in order to add the treatment in the database.

## Data Checking ##

Before adding the treatment, the Activity first checks the data:

* _start date_ should not be expired, i.e. it must be today or later. Note that this factor doesn't depend on the time, but only the date, which means that _start date_ must be after today at 00:00.
* _start date_ must be before  _end date_.
* _frequency_ is a strictly positive number.
* _quantity_ is a strictly positive number.

If at least one of there constraints aren't respected, a Toast displays the error. Otherwise, the POST Request is sent.

## Add Treatment into Database ##

The Activity sends a POST request at _/files/{patient_id}/treatments_ in order to add the new Treatment into database. It then waits for a response. If this response corresponds to a _Success_, it automatically parses the received _Treatment_ and goes back to _Home_ Activity. Otherwise, it displays a Toast which contains the error message.