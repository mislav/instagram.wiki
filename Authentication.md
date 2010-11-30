Authentication is performed with username/password and sessions are kept with expiring cookies.

Login
-----

POST `https://instagr.am/api/v1/accounts/login/`

Params:

* **username**: username
* **password**: password
* **device_id**: without iPhone device ID it will not work

Example response:

    {
      "status": "ok",
      "logged_in_user": <user>
    }

Sets cookies:

* **sessionid**: session ID hash
* **ds_user**: username
* **ds_user_id**: user ID

Logout
------

GET `http://instagr.am/api/v1/accounts/logout/`

    {"status": "ok"}