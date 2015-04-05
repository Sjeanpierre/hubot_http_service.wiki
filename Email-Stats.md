 * Email Stats
 * Description: Provides information about email devlieries, bounces, and complaints from aws SES service
 * Dependacies: aws-sdk
 * Routes: `/email_stats`

Examples:
---------
**Email stats for given time frame:**

Request

units can be `day|days|week|weeks`

 ```bash
 curl -X POST -H "Cache-Control: no-cache" -H "Content-Type: multipart/form-data
 -F "type=all" -F "count=2" -F "unit=weeks" http://SERVICE_URL/email_stats
 ```
 
 
Response
```json
{
  "delivered": 3699,
  "bounced": 136,
  "complaint": 0
}
```


----------
**Email records for given time frame:**

Request

units can be `day|days|week|weeks`

type can be `deliveries|bounces|complaints|stats`

 ```bash
 curl -X POST -H "Cache-Control: no-cache" -H "Content-Type: multipart/form-data
 -F "type=bounces" -F "count=2" -F "unit=weeks" http://SERVICE_URL/email_stats
 ```
 
 
Response
```json
{
  "disposition": "bounced",
  "date": "03/31/15 02:06PM",
  "message_id": "8c279622-97a1-5c2b-96e0-dbb750ae5fa5",
  "account": "231133121126",
  "recipient": "rscrocco@stellarallainces.com",
  "details": {
    "bounce_details": {
      "bounce_reason": "smtp; 554 4.4.7 Message expired: unable to deliver in 840 minutes.<421 4.4.0 Unable to lookup DNS for stellarallainces.com>",
      "bounce_subtype": "General",
      "bounce_type": "Transient"
    }
  }
}
```


----------
**Deliveries for specific date or dates:**

Request

type can be `deliveries|bounces|complaints|stats`

multiple dates can also be specificed by using keys `date1` and `date2` instead of `date`

```bash
curl -X POST -H "Cache-Control: no-cache" -H "Content-Type: multipart/form-data
-F "type=deliveries" -F "date=04/04/2015" http://localhost:9292/email_stats
```


Response

array of the delivery records
```json
[
{
 "disposition": "delivered",
 "date": "04/04/15 09:01AM",
 "message_id": "f9fb2245-977a-1c1c-2e2e-6fdc7589140a",
 "account": "000111222333",
 "recipient": "sample_email@example.com",
 "details": {
   "delivery_details": {
     "status": "250 <0000014c8485b956-ddaa3178-4514-4488-a482-61af91e4bffb-000000@us-west-2.amazonses.com> Queued mail for delivery",
     "processing_time": "0.883E3"
     }
 }
},
...]
```  