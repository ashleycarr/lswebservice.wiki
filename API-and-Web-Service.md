#API and Web Service:

##API Message Formatting
Http calls to the web service are to be in JSON format.

Importantly, the "Content-Type" header must be set to "application/json".

The JSON request itself must contain the following three parameters:

* "lat" - A valid latitude floating point number between +/- 90 degrees.
* "lon" - A valid longitude floating point number between +/- 180 degrees.
* "numResults" - A positive integer representing how many professionals to return.

##Example Request
```JSON
    {
      "lat": -31.8909840,
      "lon": 115.7871080,
      "numResults": 5
    }
'
##Reponse
Upon receiving a correctly formatted request, the server will respond with the result set.  This result set contains an array of professionals under "results" with the following keys.

* "id" - The primary key identifier for that result.  Used to distinguish between records for local database storage on the Android application.
* "name" - The name of the professional
* "address" - The address of the professional
* "email" - The email of the professional
* "latitude" - The latitude of the professional
* "longitude" - The longitude of the professional
* "distance" - The distance in meters between the latitude and longitude provided in the request, and the professional.

Following the result set is an array of statistics of the request with the following keys for debug purposes:

* "queryTime" - the time in milliseconds the query took to process on the remote server
* "searchRadius" - the area the search algorithm had to look around the location provided in the request to provide the results. 


##Example Response
    {
      "results": [
        {
          "id": 3,
          "name": "Miss Talya Carter",
          "address": "166 Brighton Road, Suite 13, Level 3 Scarborough WA 6019",
          "phone": "0472517816",
          "email": "info@tlcpsychologicalservices.com.au",
          "latitude": -31.8978224,
          "longitude": 115.7746571,
          "distance": 1423.854858
        },
        {
          "id": 2,
          "name": "Dr Craig Harms",
          "address": "4B / 151 Herdsman Parade Wembley WA 6014",
          "phone": "0892841767",
          "email": "CHarms@westhealth.com.au",
          "latitude": -31.9329815,
          "longitude": 115.804442,
          "distance": 2801.666504
        },
        {
          "id": 1,
          "name": "Ms Theodora Volleman",
          "address": "Suite 1, 118 Flora Tce, Flora Wellbeing Centre North Beach WA 6020",
          "phone": "0472517816",
          "email": "info@tlcpsychologicalservices.com.au",
          "latitude": -31.861,
          "longitude": 115.758,
          "distance": 3547.276855
        },
        {
          "id": 4,
          "name": "Dr Sarron Goldman",
          "address": "210 Wanneroo Road, Unit 3b Lake Goollelal Medical Centre, Coolbinia WA 6050",
          "phone": "0863045824",
          "email": "sarrongoldman@yahoo.com.au",
          "latitude": -31.913,
          "longitude": 115.854,
          "distance": 7515.653809
        },
        {
          "id": 5,
          "name": "Ms Wendy Britten",
          "address": "10 Grosvenor Road  Mount Lawley WA 6050",
          "phone": "0893712569",
          "email": "wendyjb@westnet.net.au",
          "latitude": -31.934605,
          "longitude": 115.8710275,
          "distance": 9570.018555
        }
      ],
      "statistics": {
        "queryTime": "39.192ms",
        "searchRadias": "28.4672km"
      }
    }

##Error Handling
Should the server receive an invalid request, it will simply respond with a JSON message with an "ErrorMessage" key with a string explaining the error.  For example if the request contains an invalid latitude or longitude the server will respond with:

    {
        "ErrorMessage": "APIRequest: Invalid client coordinates."
    }