# User account

## Basic info for current user

GET `http://instagram.com/api/v1/accounts/current_user/`

    {
      "user": <user>,
      "status": "ok"
    }

## Update account info

POST `http://instagram.com/accounts/edit_inapp/`

Params:

* **first_name**
* **last_name**
* **email**
* **username**
* **phone_number**
* **gender**: "1" for male, "2" female
* **birthday_month**: 1 - 12
* **birthday_day**
* **birthday_year**
* **biography**(for bio)
* **external_url**
The response to this resource is an *HTML page*. Safely discard.

## Account privacy

GET `http://instagram.com/api/v1/accounts/set_private/`

GET `http://instagram.com/api/v1/accounts/set_public/`

Making an account private means new followers will have to wait for authorization from your part. Existing followers are not affected.

Response format:

    {
      "user": <user>,
      "status": "ok"
    }
