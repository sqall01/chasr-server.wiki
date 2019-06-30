# API: Submit

In this document the API to submit GPS data to the server is explained. If you host the server yourself, it is reachable via the `submit.php` file. If you are using the ChasR service, it is reachable via [https://alertr.de/chasr/submit.php](https://alertr.de/chasr/submit.php).

# Table of Contents

* [Authentication](#authentication)
* [Submit GPS Data](#submit_data)


<a name="authentication"/>

# Authentication

Each API request requires you to authenticate yourself. The authentication can be done in two ways: send user credentials as HTTP POST parameter or send the session ID with your cookie.

When sending the user credentials as HTTP POST parameter, they have to be provided as the variables `user` and `password`. An example looks like the following:

```
HTTP POST data:
user=MyUsername&password=MySecretPassword
```

After authenticating via HTTP POST parameter, the server will send you a session ID in a cookie. With the help of this session ID, you can now authenticate without user credentials by just providing the session ID in your cookie.

However, if you do not want to authenticate with the session ID, you can always resort to providing the user credentials via HTTP POST parameter.


<a name="submit_data"/>

# Submit GPS Data

This request will store the provided GPS data for the given device for your user.

This API request needs to also provide an authentication of yourself. How you can authenticate yourself is described in the [Authentication](#authentication) section.

The request contains the following HTTP POST parameters:

* `gps_data` contains a JSON string that contains the GPS data to store for the device.

The JSON object has to be an array containing objects. Each object has the following fields:

* `device_name`: The name of the device.
* `utctime`: The UTC time of the GPS position (given as UNIX timestamp).
* `iv`: The IV used to encrypt this GPS position in AES256-CBC.
* `lat`: The encrypted latitude of the GPS position in PKCS#7 format as HEX string (exactly 32 characters).
* `lon`: The encrypted longitude of the GPS position in PKCS#7 format as HEX string (exactly 32 characters).
* `alt`: The encrypted altitude of the GPS position in PKCS#7 format as HEX string (exactly 32 characters).
* `speed`: The encrypted speed of the GPS position in PKCS#7 format as HEX string (exactly 32 characters).
* `authtag`: The HMAC-SHA256 build from the unencrypted values in the form HMAC(`device_name` | `utctime` | `lat` | `lon` | `alt` | `speed`) as HEX (exactly 64 characters).

The response will be provided in JSON format. The `code` field gives the error code of the request. The different error codes are explained on the [Error Codes](API_Error_Codes) page.

An example request and response to add GPS positions for the device `MyOwnDeviceName` looks like the following:

```
Request:
https://alertr.de/chasr/submit.php

HTTP POST data:
gps_data=[
               {
                    "device_name": "MyOwnDeviceName",
                    "utctime": 1524822825,
                    "iv": "c46632130fd2b9b60a74ff4efeb08192",
                    "lat": "7dc5139644f1a5e6ea1a60c1e17cfc40",
                    "lon": "8502f671fa44c53f9fa3d1e3d2d29bc5",
                    "alt": "da3e1be53dca26bb7cf4f8ba70994c77",
                    "speed": "16f7a101537587ee3fa483cbfc5ce2e1",
                    "authtag": "b894e85e75d280c4859c3d35016ab72d6d42a53d1c1928bf1a501cdbeb486380"
               },
               {
                    "device_name": "MyOwnDeviceName",
                    "utctime": 1524822765,
                    "iv":" 5cc356d00b2429c1b8983dc7606cb435",
                    "lat": "f27bddaa767e56775e2e182c6faf8da6",
                    "lon": "cdd79799211521daab9c350074fa0066",
                    "alt": "b33ec6a9a3d5e22e0832a01f19d19d65",
                    "speed": "81b009ef1aeeebf5f723f417877b4ca5",
                    "authtag": "c18db735bfad105500290ed4d6ae0e759f7b04d2efdc77e8b1a68e6faf2759b3"
               },
               {
                    "device_name":"MyOwnDeviceName",
                    "utctime": 1524822761,
                    "iv": "1c149e4cc2a244a4a51055e011171d15",
                    "lat": "447cbbf53d441a433172328b84340215",
                    "lon": "0664951c3adcd34976fabc01d2d6cccf",
                    "alt": "5faf7a9247e3329e269c83643a83d097",
                    "speed": "df9af0164699861369dda09124593d5d",
                    "authtag": "255d242ce84f1e6b63a36b5580da2d3e8cd3012ee4b91f427f40269d998d4db5"
               }
          ]

Response:
{
     "Code": 0
}
```