** G00303598 -- Morgan Reilly **
Mobile Applications Development
Project 2018
-------------------------------
**5Hour/3Day Forecast page**

This page is accessed from the navigation button on the main page.
When this page is loaded it uses the gps of the device to find your current coordinates.
This works well on chrome and iOS but not on android (** See issue 2).
If the gps fails to retrieve the data random coordinates are used instead.
There is an input for for the user to specify lat and lon coords.
Included in the footer of the page there is a button to randomise coordinates.

The data contained on this page uses an api and json data from openweatherapi.com