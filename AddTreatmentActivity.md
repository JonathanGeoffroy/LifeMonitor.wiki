# AddTreatmentActivity #

## Overview ##
The _AddTreatmentActivity_ first displays a form which lets user enter a new _Treatment_ manually. This Activity verifies user's data before sending a POST Request to the REST Service in order to add the treatment.

## User Data Checking ##
Before adding the treatment, the Activity first verifies user data:

* _start date_ should is not expired, i.e. is after today. Note that this factor doesn't depends on the time, but only the date, which means that _start date_ must be after today at 00:00.
* _dosage_ is a positive number

If at least one of there constraints aren't respect, a Toast displays the error. Otherwise, the POST Request is sent.

## Add Treatment into Database ##
If data are corrects, the Activity sends a POST request at _/files/1/treatments_ in order to add the new Treatment into database. It then waits for a response. If this response corresponds to a _Success_, it automatically parses the new _Treatment_ and goes back to _Home_ Activity. Otherwise, it displays a Toast which contains the error message.