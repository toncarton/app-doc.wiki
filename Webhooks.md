# How to use webhooks with toncarton

## 1. Get the toncarton API key
You will find this key on your dashboard 

<img width="480" alt="Screenshot 2020-07-21 at 13 02 27" src="https://user-images.githubusercontent.com/1662759/88047881-9b363800-cb52-11ea-8c22-9c36af0e1233.png">



## 2. Authenticate
| header | usage |
|-----|-----|
|X-API-KEY| your account API key |


We will use the `auth` to test if our credential is working, if the API respond with the name of your account, your are good to go !

```bash
curl -i -H "X-API-KEY: API_KEY" https://api2.toncarton.com/hooks/zapiers/auth

HTTP/1.1 200 OK
Server: Cowboy
Date: Tue, 21 Jul 2020 09:55:41 GMT
Connection: keep-alive
X-Frame-Options: ALLOWALL
Content-Type: application/json; charset=utf-8
Etag: W/"38280b2855c9a6e5ec226d13719b8952"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: a4760296-74f4-4563-8085-220dcea3ad1e
X-Runtime: 0.008449
Strict-Transport-Security: max-age=31536000; includeSubDomains
Transfer-Encoding: chunked
Via: 1.1 vegur

{"company_name":"YOUR COMPANY NAME"}%
```

# The serious game begins now!

To use webhooks, your application should subscribe to a travel event by providing a URL callback.
When the event is met, toncarton will use this URL to post the content of the event

## 1. Subscribe to an event

|URL| `https://api2.toncarton.com/hooks/zapiers/subscribe`|
|----|-----|
|METHOD| `POST`|

PARAMS:

| parms| usage|
|------|------|
|`url`|  The callback URL, this should be your endpoint|
|`type`| The travel event type your interested in ( see travel events for more information )|



```bash
curl -XPOST -i -H "X-API-KEY: API_KEY" --data "url=http://server.com/events&type=travel_terminated" https://api2.toncarton.com/hooks/zapiers/subscribe
HTTP/1.1 200 OK
Server: Cowboy
Date: Tue, 21 Jul 2020 10:11:29 GMT
Connection: keep-alive
X-Frame-Options: ALLOWALL
Content-Type: application/json; charset=utf-8
Etag: W/"13a928cd42f608957becba70fc9b2dac"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: ba289a86-3e16-42e5-a678-876a6a7a9afb
X-Runtime: 0.041567
Strict-Transport-Security: max-age=31536000; includeSubDomains
Transfer-Encoding: chunked
Via: 1.1 vegur

{"id":86}  <== The HOOK ID
```

Now, when any travel is terminated by a driver, you will receive on your endpoint all the data.
You should save the hook ID in your database to be able to unsubscribe later.


## 2. Unsubscribe from an event

|URL| `https://api2.toncarton.com/hooks/zapiers/unsubscribe/HOOK_ID`|
|---|---|
|METHOD| `DELETE`|

```bash
curl -XDELETE -i -H "X-API-KEY: API_KEY" https://api2.toncarton.com/hooks/zapiers/unsubscribe/87
HTTP/1.1 200 OK
Server: Cowboy
Date: Tue, 21 Jul 2020 10:16:54 GMT
Connection: keep-alive
X-Frame-Options: ALLOWALL
Content-Type: application/json; charset=utf-8
Etag: W/"c955e57777ec0d73639dca6748560d00"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: f1aa99a2-ae51-4479-8592-ed2d30c0935a
X-Runtime: 0.013031
Strict-Transport-Security: max-age=31536000; includeSubDomains
Transfer-Encoding: chunked
Via: 1.1 vegur

{"success":true}
```

# Fetch sample to analyze the data sent to your server
You can fetch data example from toncarton for each `event type` to understand the data structure

|URL| `https://api2.toncarton.com/hooks/zapiers/sample?type=TRAVEL_EVENT`|
|---|--|
|METHOD| `GET`|

```
curl -XGET -H "X-API-KEY: API_KEY" "https://api2.toncarton.com/hooks/zapiers/sample?type=travel_accepted" | jq '.'

{
  "id": 11327,
  "state": "reserved",
  "truck_capacity_needed": 15,
  "distance_transportation": 1934,
  "duration_handling": 0,
  "price_transportation_ht": 7417,
  "price_handling_ht": 0,
  "total_price_ht": 7417,
  "persons_needed": 0,
  "beginning_date": "2020-07-25T15:00:00.000+02:00",
  "ending_date": "2020-07-25T15:00:00.000+02:00",
  "additional_notes": "\n\n###\n# ÉTAPE 1 : 6 Rue Olivier Métra, Paris, France\n###\n\nAppartement se situant au premier étage\n===\n\n\n\n\n###\n# ÉTAPE 2 : 60 Rue des Cascades, Paris, France\n###\n\nAppartement se situation au RDC\n===\n\n",
  "tracked": false,
  "name": "Transport",
  "token": "token",
  "tracking_url": "https://pro.toncarton.com/web/travels/11327/tracking?token=token",
  "public_url": "https://pro.toncarton.com/dashboard/companies/public/travels/11327?token=token",
  "company_name": "toncarton",
  "items": [
    {
      "id": 6,
      "name": "Lit simple",
      "quantity": 1
    },
    {
      "id": 147,
      "name": "Fauteuil petit",
      "quantity": 1
    },
    {
      "id": 1,
      "name": "Table 2 personnes",
      "quantity": 1
    },
    {
      "id": 95,
      "name": "Machine à laver",
      "quantity": 1
    },
    {
      "id": 21,
      "name": "Table basse",
      "quantity": 3
    },
    {
      "id": 129,
      "name": "Armoire basse",
      "quantity": 1
    },
    {
      "id": 131,
      "name": "Bibliothèque petite",
      "quantity": 1
    },
    {
      "id": 7,
      "name": "Chaise simple",
      "quantity": 2
    },
    {
      "id": 9,
      "name": "Carton standard < 5 kg  ",
      "quantity": 15
    },
    {
      "id": 58,
      "name": "Valise",
      "quantity": 1
    },
    {
      "id": 65,
      "name": "Plante grande",
      "quantity": 1
    },
    {
      "id": 63,
      "name": "Plante petite",
      "quantity": 2
    },
    {
      "id": 31,
      "name": "Four",
      "quantity": 1
    },
    {
      "id": 175,
      "name": "Télévision petite",
      "quantity": 1
    },
    {
      "id": 151,
      "name": "Lampe grande",
      "quantity": 1
    },
    {
      "id": 51,
      "name": "Tableau moyen",
      "quantity": 1
    },
    {
      "id": 109,
      "name": "Guitare",
      "quantity": 1
    },
    {
      "id": 164,
      "name": "Poubelle grande",
      "quantity": 1
    },
    {
      "id": 166,
      "name": "Frigo Réfrigérateur petit",
      "quantity": 1
    }
  ],
  "customer": {
    "id": 20686,
    "name": "john doe",
    "phone_number": "06--------",
    "phone_number_formatted": "+336-------",
    "email": "------@yahoo.fr"
  },
  "addresses": [
    {
      "id": 58744,
      "address_complete": "6 Rue Olivier Métra, Paris, France, 75020",
      "locality": "Paris",
      "postal_code": 75020,
      "country": "FR",
      "lat": 48.8718745,
      "lng": 2.3953245,
      "floor_nb": -1,
      "stairs_small": null,
      "elevator_presence": false,
      "elevator_small": null,
      "step": 0
    },
    {
      "id": 58745,
      "address_complete": "60 Rue des Cascades, Paris, France, 75020",
      "locality": "Paris",
      "postal_code": 75020,
      "country": "FR",
      "lat": 48.8722916,
      "lng": 2.3904687,
      "floor_nb": -1,
      "stairs_small": null,
      "elevator_presence": false,
      "elevator_small": null,
      "step": 1
    }
  ],
  "contacts": [],
  "event": {
    "name": "accepted",
    "data": {
      "driver_id": 236,
      "driver_name": "Mostefa",
      "driver_email": "moha@gmail.com",
      "driver_phone": "06-------",
      "registration_number": "AF ---- AS ",
      "driver_phone_formatted": "+336-------"
    }
  }
}
```

# Travel Data event 

* travel_edited
* travel_accepted
* travel_assigned
* travel_created
* travel_tracked
* travel_terminated
* travel_canceled
