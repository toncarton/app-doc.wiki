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



## Events

### Travel event types 
| event name     | description |
|------------------|-----  |
| travel_edited | when travel is edited |
| travel_accepted | when travel is accepted by a driver |
| travel_assigned | when travel is assigned to a driver |
| travel_created | when travel is created |
| travel_tracked | when travel is started by the driver |
| travel_terminated | when travel is terminated |
| travel_canceled | when travel is canceled |
| travel_attachment | when driver attach delivery proofs to the travel |
| travel_step_started | when driver start a step that belongs to the travel |
| travel_step_terminated | when driver terminates a step that belongs to the travel |
| travel_driver_location | when driver emit a GPS location |
| iot_message | when a sensor message is collected |

### Order event types 
| event name     | description |
|------------------|-----  |
| order_created | when order is created |
| order_edited | when order is edited |
| order_published | when order is confirmed |
| order_planned | when orded is planned (attached to a route) |
| order_unplanned | when order is unplanned |
| order_on_delivery | when order is it's way to be delivered (the attached route started) |
| order_step_started | when order delivery step started ( driver is heading to the order location ) |
| order_step_terminated | when the order delivery step is terminated ( driver has completed the order, usually contains all proofs of delivery) |
| order_delivered | when order delivery succeeds |
| order_failed | when order delivery failed |
| order_canceled | when the order is canceled |
| order_dispatching | when order exits a location / warehouse |
| order_receiving | when order is received on a location / warehouse |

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

```bash
curl -XGET -H "X-API-KEY: API_KEY" "https://api2.toncarton.com/hooks/zapiers/sample?type=travel_attachment" | jq '.'
```

```json
{
  "id": 12,
  "state": "pending",
  "truck_capacity_needed": 1,
  "distance_transportation": 21538,
  "duration_handling": 3780,
  "price_transportation_ht": 3667,
  "price_handling_ht": 1583,
  "total_price_ht": 5250,
  "persons_needed": 1,
  "beginning_date": "2020-07-19T02:00:00.000+02:00",
  "ending_date": "2020-07-19T03:00:00.567+02:00",
  "additional_notes": "\r\n",
  "tracked": false,
  "name": "Transport",
  "token": "11bb2d04579f5c49",
  "tracking_url": "https://pro.toncarton.com/web/travels/12/tracking?token=token",
  "public_url": "https://pro.toncarton.com/dashboard/companies/public/travels/12?token=token",
  "company_name": "client joyeux",
  "items": [
    {
      "id": 1,
      "name": "carton",
      "quantity": 1
    }
  ],
  "customer": {
    "id": 37,
    "name": "chakib",
    "phone_number": "0677112212",
    "phone_number_formatted": "+33677112212",
    "email": "toto@toncarton.com"
  },
  "addresses": [
    {
      "address_complete": "12 Rue de Rivoli, 75004 Paris, France",
      "locality": "Paris",
      "postal_code": 75004,
      "country": null,
      "lat": 48.8556174,
      "lng": 2.3600226,
      "floor_nb": -1,
      "elevator_presence": false,
      "step": 0,
      "insight_data": null,
      "label": "",
      "notes": null,
      "timewindow_earliest": null,
      "timewindow_latest": null,
      "attachments": [
        {
          "type_name": "notes",
          "data": {
            "text": "RAS",
            "address_label": "",
            "address_complete": "12 Rue de Rivoli, 75004 Paris, France"
          },
          "file_urls": []
        }
      ],
      "contacts": []
    },
    {
      "address_complete": "16 Boulevard Maurice Berteaux, 94100 Saint-Maur-des-Fossés, France",
      "locality": "Saint-Maur-des-Fossés",
      "postal_code": 94100,
      "country": null,
      "lat": 48.8102917,
      "lng": 2.470913,
      "floor_nb": 1,
      "elevator_presence": false,
      "step": 1,
      "insight_data": null,
      "label": "domicile",
      "notes": "",
      "timewindow_earliest": null,
      "timewindow_latest": null,
      "attachments": [
        {
          "type_name": "notes",
          "data": {
            "text": "livraison OK",
            "address_complete": "16 Boulevard Maurice Berteaux, 94100 Saint-Maur-des-Fossés, France"
          },
          "file_urls": []
        },
        {
          "type_name": "photos",
          "data": {
            "address_label": "domicile",
            "address_complete": "16 Boulevard Maurice Berteaux, 94100 Saint-Maur-des-Fossés, France"
          },
          "file_urls": [
            "http://pro.toncarton.com/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBCZz09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--33b78b74a6f86934c484db8ad910e31db6f97fc8/Screenshot%202020-09-29%20at%2016.36.31.png",
            "http://pro.toncarton.com/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBCdz09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--fd46a1c9018929577bb6fd36708e2a778cdf7be2/Screenshot%202020-09-29%20at%2016.36.31.png",
            "http://pro.toncarton.com/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBGdz09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--472ab1dc88a74c72253a29d0165f10cce5357fa4/699C5E3C-29DD-429B-88F4-204B18696F14.png"
          ]
        },
        {
          "type_name": "signature",
          "data": {
            "address_label": "domicile",
            "customer_name": "",
            "address_complete": "15Boulevard Maurice Berteaux, 94100 Saint-Maur-des-Fossés, France",
            "signature_base64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAPoAAACWCAYAAAD32pUcAAADpklEQVR4Xu3TAQEAAAjCMO1f2h5+NmDIjiNA4L3Avk8oIAECY+iegEBAwNADJYtIwND9AIGAgKEHShaRgKH7AQIBAUMPlCwiAUP3AwQCAoYeKFlEAobuBwgEBAw9ULKIBAzdDxAICBh6oGQRCRi6HyAQEDD0QMkiEjB0P0AgIGDogZJFJGDofoBAQMDQAyWLSMDQ/QCBgIChB0oWkYCh+wECAQFDD5QsIgFD9wMEAgKGHihZRAKG7gcIBAQMPVCyiAQM3Q8QCAgYeqBkEQkYuh8gEBAw9EDJIhIwdD9AICBg6IGSRSRg6H6AQEDA0AMli0jA0P0AgYCAoQdKFpGAofsBAgEBQw+ULCIBQ/cDBAIChh4oWUQChu4HCAQEDD1QsogEDN0PEAgIGHqgZBEJGLofIBAQMPRAySISMHQ/QCAgYOiBkkUkYOh+gEBAwNADJYtIwND9AIGAgKEHShaRgKH7AQIBAUMPlCwiAUP3AwQCAoYeKFlEAobuBwgEBAw9ULKIBAzdDxAICBh6oGQRCRi6HyAQEDD0QMkiEjB0P0AgIGDogZJFJGDofoBAQMDQAyWLSMDQ/QCBgIChB0oWkYCh+wECAQFDD5QsIgFD9wMEAgKGHihZRAKG7gcIBAQMPVCyiAQM3Q8QCAgYeqBkEQkYuh8gEBAw9EDJIhIwdD9AICBg6IGSRSRg6H6AQEDA0AMli0jA0P0AgYCAoQdKFpGAofsBAgEBQw+ULCIBQ/cDBAIChh4oWUQChu4HCAQEDD1QsogEDN0PEAgIGHqgZBEJGLofIBAQMPRAySISMHQ/QCAgYOiBkkUkYOh+gEBAwNADJYtIwND9AIGAgKEHShaRgKH7AQIBAUMPlCwiAUP3AwQCAoYeKFlEAobuBwgEBAw9ULKIBAzdDxAICBh6oGQRCRi6HyAQEDD0QMkiEjB0P0AgIGDogZJFJGDofoBAQMDQAyWLSMDQ/QCBgIChB0oWkYCh+wECAQFDD5QsIgFD9wMEAgKGHihZRAKG7gcIBAQMPVCyiAQM3Q8QCAgYeqBkEQkYuh8gEBAw9EDJIhIwdD9AICBg6IGSRSRg6H6AQEDA0AMli0jA0P0AgYCAoQdKFpGAofsBAgEBQw+ULCIBQ/cDBAIChh4oWUQChu4HCAQEDD1QsogEDN0PEAgIGHqgZBEJGLofIBAQMPRAySISMHQ/QCAgYOiBkkUkYOh+gEBAwNADJYtIwND9AIGAgKEHShaRwAFPTACXYqgWDAAAAABJRU5ErkJggg=="
          },
          "file_urls": [
            "https://pro.toncarton.com/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBJQT09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--7ad364adeda2c264e7e9dca29a6b5fe524c17193/signature_customer"
          ]
        }
      ],
      "contacts": [
        {
          "id": 75,
          "name": "Audrey",
          "email": "",
          "phone_number": "0512223311",
          "travel_id": 12,
          "created_at": "2020-07-20T18:50:28.578+02:00",
          "updated_at": "2020-10-04T22:28:58.276+02:00",
          "label": "Étape 2",
          "trackable": false,
          "step": 1,
          "notify": true
        }
      ]
    }
  ],
  "event": {
    "name": "attachment",
    "data": {
      "address": "12 Rue de Rivoli, 75004 Paris, France",
      "driver_id": 2,
      "driver_name": "driver4",
      "driver_email": "driver4@drive.com",
      "driver_phone": "0811223344",
      "address_label": "",
      "attachment_id": 12,
      "driver_phone_formatted": "+33811223344"
    },
    "attachment": {
      "type_name": "notes",
      "data": {
        "text": "RAS",
        "address_label": "",
        "address_complete": "12 Rue de Rivoli, 75004 Paris, France"
      },
      "file_urls": []
    }
  }
}

```
