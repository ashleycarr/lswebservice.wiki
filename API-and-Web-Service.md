##API Message Formatting
HTTP Post Request calls to the web service are to be in JSON format.

Importantly, the "Content-Type" header must be set to "application/json".

The JSON request itself must contain the following three parameters:

* __"lat"__
    * A valid latitude floating point number between +/- 90 degrees.
* __"lon"__
    * A valid longitude floating point number between +/- 180 degrees.
* __"numResults"__
    * A positive integer representing how many professionals to return.

##Example Request
```JSON
{
  "lat": -31.8909840,
  "lon": 115.7871080,
  "numResults": 5
}
```

##Reponse
Upon receiving a correctly formatted request, the server will respond with the result set.  This result set contains an array of professionals under "results" with the following keys.

* __"id"__
    * The primary key identifier for that result.  Used to distinguish between records for local database storage on the Android application.
* __"name"__
    * The name of the professional
* __"address1"__
    * The first address line of the professional, this contains any details such as the building/shop name, and floor, shop or room numbers etc. This field is optional and may be an empty string.
* __"address2"__
    * The second address line of the professional, this contains the actual street address.  This field is not optional.
* __"state"__
    * The state the professional resides
* __"postcode"__
    * The professional's postcode
* __"email"__
    * The email of the professional
* __"latitude"__
    * The latitude of the professional
* __"longitude"__
    * The longitude of the professional
* __"distance"__
    * The distance in meters between the latitude and longitude provided in the request, and the professional.

Following the result set is an array of statistics of the request with the following keys for debug purposes:

* __"queryTime"__
    * the time in milliseconds the query took to process on the remote server
* __"searchRadius"__
    * the diameter in km the geolocation algorithm searched around the location provided in the request to provide the results.

##Example Response
```JSON
{
  "results": [
    {
      "id": 30,
      "name": "Julia Griffiths",
      "address1": "Unit 3",
      "address2": "211 Park Street, Subiaco",
      "state": "WA",
      "postcode": 6008,
      "phone": "0412919731",
      "email": "jgpsych@iinet.net.au",
      "latitude": -31.94985,
      "longitude": 115.82523,
      "distance": 1522.324585
    },
    {
      "id": 32,
      "name": "Aaronlea Psychology Service",
      "address1": "Suite 38, Subiaco Mews",
      "address2": "375 Hay Street, Subiaco",
      "state": "WA",
      "postcode": 6008,
      "phone": "0893806099",
      "email": "",
      "latitude": -31.9474868,
      "longitude": 115.8265732,
      "distance": 1703.553467
    },
    {
      "id": 29,
      "name": "Vital Conversations",
      "address1": "",
      "address2": " 246 Churchill Avenue, Subiaco",
      "state": "WA",
      "postcode": 6008,
      "phone": "0893828274",
      "email": "info@vitalconversations.com.au",
      "latitude": -31.94767,
      "longitude": 115.82747,
      "distance": 1759.341309
    },
    {
      "id": 31,
      "name": "Cesar Ariza Millan",
      "address1": "Vital Conversations",
      "address2": "246 Churchill Avenue, Subiaco",
      "state": "WA",
      "postcode": 6008,
      "phone": "0893828274",
      "email": "info@vitalconversations.com.au",
      "latitude": -31.94767,
      "longitude": 115.82747,
      "distance": 1759.341309
    },
    {
      "id": 18,
      "name": "Tony Schneider",
      "address1": "Suite 5",
      "address2": "5 Colin Street, West Perth",
      "state": "WA",
      "postcode": 6005,
      "phone": "0893214145",
      "email": "schneider@iinet.net.au",
      "latitude": -31.9521355,
      "longitude": 115.840563,
      "distance": 2830.314209
    }
  ],
  "statistics": {
    "queryTime": "5.736ms",
    "searchRadius": "3.5584km"
  }
}
```

##Error Handling
Should the server receive an invalid request, it will simply respond with a JSON message with a single  "errorMessage" key with a string explaining the error.  For example if the request contains an invalid latitude or longitude the server will respond with:

```JSON
{
    "errorMessage": "APIRequest: Invalid client coordinates."
}
```