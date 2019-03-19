```
## studios
id: varchar(36)
name: varchar(100)
hourly_price: smallint
user_id: varchar(36)
status: varchar(20)
studio_description_id: varchar(36)
studio_location_id: varchar(36)

## studio_descriptions
id: varchar(36)
description: text
minimum_duration: varchar(50)
studio_hours: varchar(50)
past_clients: text
audio_samples: text
studio_rules: text

## studio_features
id: varchar(36)
name: varchar(50)
description: text
studio_id: varchar(36)

## studio_locations
id: varchar(36)
address: varchar(255)
address_building: varchar(50)
city_id: varchar(255)

## studio_types
id: varchar(36)
name: varchar(100)
studio_id: varchar(36)

## studio_reviews
id: varchar(36)
value: float(2) //filled stars 0-5
description: text
date: datetime
user_id: varchar(36)
studio_id: varchar(36)

## studio_booking_requests
id: varchar(36)
start_time: time
end_time: time
date: date
user_id: varchar(36)
studio_id: varchar(36)

## cities
id: varchar(36)
name: varchar(255)
country: varchar(50)

## photos
id: varchar(36)
imageable_type: varchar(50)
imageable_id: varchar(36)
path: text
order: tinyint //order in studio overview page, always 0 for user's avatars

## users
id: varchar(36)
first_name: varchar(100)
last_name:  varchar(100)
email:      varchar(100)
phone:      varchar(15)
bio:        text
status: varchar(50)
crypted_password: text(510)
password_salt: text(510)
login_count: integer
failed_login_count: integer
current_login_at: datetime
last_login_at: datetime
current_login_ip: varchar(100)
last_login_ip: varchar(100)
persistence_token text(510) //
single_access_token text(510)// invitation and registration user used by popular authentification libraries
perishable_token text(510)//

## social_links
id: varchar(36)
name: varchar(100)
url: varchar(255)
user_id: varchar(36)

## messages
id: varchar(36)
sender_id: varchar(36)
recipient_id: varchar(36)
body: text
time: datetime
status: varchar(50)

## subscriptions
id: varchar(36)
name: varchar(50)
monthly_price: float(2)
status: varchar(50)
description: text

## users_subscriptions
id: varchar(36)
user_id: varchar(36)
subscription_id: varchar(36)

## billing_info // keep payment history for user
id: varchar(36)
user_id: varchar(36)
subscription_id: varchar(36)
payed_at: datetime
price: float(2)
status: varchar(50)

## payments_info
id: varchar(36)
first_name: varchar(100)
last_name:  varchar(100)
birth_date: date
month: date
year: date
user_id: varchar(36)
payment_address_id: varchar(36)
bank_details_id: varchar(36)

## payment_address
id: varchar(36)
country_name: varchar(50)
street_address: varchar(255)
postal_code: varchar(50)
city: varchar(100)

## bank_details
id: varchar(36)
account_number: varchar(255)

## bank_additional_details
id: varchar(36)
name: varchar(100)
value: varchar(255)
bank_details_id: varchar(36)
```