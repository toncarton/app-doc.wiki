# How to use webhooks with toncarton

## 1. Get the toncarton API key
You will find this key on your dashboard 

[pic of the dashboard with the key]

## 2. Authenticate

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
URL: `https://api2.toncarton.com/hooks/zapiers/subscribe`
METHOD: `POST`
PARAMS: `url`:  The callback URL, this should be your endpoint
        `type`: The travel event type your interested in ( see travel events for more information )
 


```bash
curl -i -H "X-API-KEY: API_KEY" --data "url=http://server.com/events&type=travel_terminated" https://api2.toncarton.com/hooks/zapiers/subscribe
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

{"id":86}
```

Now, when any travel is terminated by a driver, you will receive on your endpoint all the data
