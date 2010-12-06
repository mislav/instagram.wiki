Authentication is performed with username/password and sessions are kept with HTTP cookies.

## Login

POST `https://instagr.am/api/v1/accounts/login/`

Params:

* **username**: username
* **password**: password
* **device_id**: required; submit a fake iPhone device ID like "0000"

The device ID is a 40 char hex string that's unique for every Apple device. If you don't know your device ID, use any non-empty string; it can be shorter than 40 characters. Use a value that's obviously fake so Instagram people can filter it out from real values.

Example response:

    {
      "status": "ok",
      "logged_in_user": <user>
    }

Cookies that are set in the response:

* **sessionid**: session ID hash
* **ds_user**: username
* **ds_user_id**: user ID

You should include these cookies in subsequent requests to API resources, since most of them require authentication. Some of the cookies are set to expire; however the server still accepts them after the expiry date, so it seems they can be used permanently.

In case of failure, responses are as follows:

    # missing params:
    {"status": "fail", "message": "invalid parameters"}
    
    # authentication failed:
    {"status": "fail", "message": "Invalid username/password"}

All responses, even the failures, are returned with an HTTP 200 status code.

## Logout

GET `http://instagr.am/api/v1/accounts/logout/`

    {"status": "ok"}