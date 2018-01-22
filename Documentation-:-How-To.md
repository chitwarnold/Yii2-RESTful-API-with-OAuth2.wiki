<div class="container">

*   [Home](/)
*   API 1.0 Documenation

<div>

# REST API (V1)

The REST API lets you interact with the App from anything that can send an HTTP request. There are many things you can do with the REST API. For example:

*   A mobile app can access App data.
*   A webserver can show data from this App on a website.
*   Applications written in any programming language can interact with data on this App.

### Quick Reference

All API access is over **HTTP**, and accessed via the <mark>http://yii2-rest-api.dockerboxes.us</mark> domain.The relative path prefix `/1/` indicates that we are currently using `version 1` of the API.

</div>

#### Register/Signup

<div class="table-responsive">

<table class="table">

<tbody>

<tr class="info ">

<th class="col-md-3">URL</th>

<th class="col-md-2">HTTP Verb</th>

<th class="col-md-4">Functionality</th>

</tr>

<tr>

<td>`/1/register`</td>

<td>**POST**</td>

<td>[Signup a user](#register)</td>

</tr>

</tbody>

</table>

</div>

#### OAuth2.0

<div class="table-responsive">

<table class="table col-md-9">

<tbody>

<tr class="info">

<th class="col-md-3">URL</th>

<th class="col-md-2">HTTP Verb</th>

<th class="col-md-4">Functionality</th>

</tr>

<tr>

<td>`/1/authorize`</td>

<td>**POST**</td>

<td>[Authorizing User account](#authorizing_user)</td>

</tr>

<tr>

<td>`/1/accesstoken`</td>

<td>**POST**</td>

<td>[Obtain Access token](#obtain_access_token)</td>

</tr>

</tbody>

</table>

</div>

#### User

<div class="table-responsive">

<table class="table">

<tbody>

<tr class="info ">

<th class="col-md-3">URL</th>

<th class="col-md-2">HTTP Verb</th>

<th class="col-md-4">Functionality</th>

</tr>

<tr>

<td>`/1/me`</td>

<td>**GET**</td>

<td>[Get User info.](#me)</td>

</tr>

<tr>

<td>`/1/logout`</td>

<td>**GET**</td>

<td>[Logout User](#logout)</td>

</tr>

</tbody>

</table>

</div>

#### Employees

<div class="table-responsive">

<table class="table">

<tbody>

<tr class="info ">

<th class="col-md-3">URL</th>

<th class="col-md-2">HTTP Verb</th>

<th class="col-md-4">Functionality</th>

</tr>

<tr>

<td>`/1/employees`</td>

<td>**GET**</td>

<td>[List Employees](#list_employees)</td>

</tr>

<tr>

<td>`/1/employees/create`</td>

<td>**POST**</td>

<td>[Create a new Employee](#create_employee)</td>

</tr>

<tr>

<td>`/1/employees/update/<id>`</td>

<td>**PUT**</td>

<td>[Update an Employee record](#update_employee)</td>

</tr>

<tr>

<td>`/1/employees/view/<id>`</td>

<td>**GET**</td>

<td>[View an Employee record](#view_employee)</td>

</tr>

<tr>

<td>`/1/employees/delete/<id>`</td>

<td>**DELETE**</td>

<td>[Delete an Employee record](#delete_employee)</td>

</tr>

</tbody>

</table>

</div>

<div id="request_format">

#### Request format

For all POST/PUT requests the request body must contain a json body.

<pre>        eg:
           {
             "username":"user123",
             "password":"password here"
           }
    </pre>

</div>

<div id="response_format">

#### Response format

The Response format for all the request is a JSON object. Whether a request succeeded is indicated by the HTTP status code. A 2xx status code indicates success, whereas a 4xx status code indicates failure. When a request fails, the response body is still JSON, but always contains the fields code and error which you can inspect to use for debugging. For example,

##### Success Response format

<pre>      {
        "status": 1,
        "data": {
            "authorization_code": "191446c4d52b7d1e5878a947443cc928",
            "expires_at": 1430429516
        }
      }
    </pre>

##### Failed Response format

<pre>      {
        "status": 0,
        "error_code": 400,
        "errors": {
            "password": [
                "Incorrect username or password."
            ]
        }
     }
    </pre>

</div>

<div id="register">

#### Register/Signup a user

To Register/SignUp a new user account.

###### Request

<pre>      curl -X POST \
      http://yii2-rest-api.dockerboxes.us/1/register \
      -H 'content-type: application/json' \
      -d '{
      "username":"user123",
      "password":"pass123",
      "email":"user123@gmail.com"
    }'

    </pre>

###### Response

<pre>      {
    "status": 1,
    "data": {
        "id": 5,
        "username": "user123",
        "email": "user123@gmail.com",
        "status": 10,
        "created_at": 1505615167,
        "updated_at": 1505615167
    }
}
        </pre>

</div>

<div id="authorizing_user">

#### Authorizing User account

To authorize a user account using their username & password.Send a POST request to the URL with the user informations then it will return an **Authorization token** which can be used to obtain an **access-token** for further API calls.

<pre>    curl -X POST \
        http://yii2-rest-api.dockerboxes.us/1/authorize \
      -H 'content-type: application/json' \
      -d '{
      "username":"user123",
      "password":"pass123"
    }'
    </pre>

When the Authorization is successful,the HTTP response will be 200 OK with a JSON object containing a status element having a success value 1.

<pre>        {
            "status": 1,
            "data": {
                "authorization_code": "eb9155aaea82d968046b01d3b9ae075f",
                "expires_at": 1430427799
                    }
        }

        </pre>

</div>

<div id="obtain_access_token">

#### Get Access token

To Obtain a new Acces token. Send a POST request with a parameter **authorization_code** obtained from the `/authorize` action.

###### Request

<pre>      curl -X POST \
          http://yii2-rest-api.dockerboxes.us/1/accesstoken \
      -H 'content-type: application/json' \
      -d '{
            "authorization_code": "376d4d0c24004aa638e1562b4d69e9c3"
         }'

    </pre>

###### Response

<pre>        {
            "status": 1,
            "data": {
                "access_token": "74191f2b7fb6da7e60be2d5bee345a8b",
                "expires_at": 1435665158
            }
        }
        </pre>

</div>

<div id="me">

#### Get User Info.

To get the User informations

###### Request

<pre>      curl -X GET \
     -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67" \
     -G  'http://yii2-rest-api.dockerboxes.us/1/me'

    </pre>

###### Response

<pre>        {
            "status": 1,
            "data": {
                "id": 5,
                "username": "user123",
                "email": "user123@gmail.com",
                "status": 10,
                "created_at": 1505615167,
                "updated_at": 1505615167
            }
        }
        </pre>

</div>

<div id="logout">

#### LogOut a user account

To LogOut a user account.

###### Request

<pre>    curl -X GET \
          -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67" \
          -G  'http://yii2-rest-api.dockerboxes.us/1/logout'

    </pre>

###### Response

<pre>        {
          "status": 1,
          "data": "Logged Out Successfully"
        }
        </pre>

</div>

<div id="list_employees">

#### List Employees

To List all employees

###### Request

<pre>    curl -X GET \
          -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67" \
          -G  'http://yii2-rest-api.dockerboxes.us/1/employees'

    </pre>

`Optional sort/filter params: page,limit,order,search[name],search[email],search[id]... etc`

###### Response

<pre>        {
            "status": 1,
            "data": [
                {
                    "id": "3",
                    "name": "John ",
                    "email": "john@gmail.com",
                    "created_at": "2017-09-16 03:09:12",
                    "updated_at": "2017-09-16 15:51:25"
                },
                {
                    "id": "5",
                    "name": "sirin",
                    "email": "sirin@gmail.com",
                    "created_at": "2017-09-16 19:57:57",
                    "updated_at": "2017-09-16 19:57:57"
                },
                {
                    "id": "7",
                    "name": "sirin",
                    "email": "sirin3@gmail.com",
                    "created_at": "2017-09-16 19:58:38",
                    "updated_at": "2017-09-16 19:58:38"
                },
                {
                    "id": "8",
                    "name": "sirin",
                    "email": "sirin5@gmail.com",
                    "created_at": "2017-09-16 20:09:12",
                    "updated_at": "2017-09-16 20:10:08"
                }
            ],
            "page": 1,
            "size": 10,
            "totalCount": 4
        }
        </pre>

</div>

<div id="create_employee">

#### Create a new Employee

To Create a new Employee record

###### Request

<pre>    curl -X POST \
          'http://yii2-rest-api.dockerboxes.us/1/employees/create' \
          -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67" \
          -H 'content-type: application/json' \
          -d '{
                  "name":"Christy",
                  "email":"christy@gmail.com"
             }'

    </pre>

###### Response

<pre>        {
            "status": 1,
            "data": {
                "id": 9,
                "name": "Christy",
                "email": "christy@gmail.com",
                "created_at": "2017-09-17 10:05:24",
                "updated_at": "2017-09-17 10:05:24"
            }
        }
        </pre>

</div>

<div id="update_employee">

#### Update an Employee record

To Update Employee record

###### Request

<pre>    curl -X PUT \
          'http://yii2-rest-api.dockerboxes.us/1/employees/update/9' \
          -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67" \
          -H 'content-type: application/json' \
          -d '{
                  "name":"christy james",
                  "email":"christy@gmail.com"
             }'

    </pre>

###### Response

<pre>        {
            "status": 1,
            "data": {
                "id": 9,
                "name": "christy james",
                "email": "christy@gmail.com",
                "created_at": "2017-09-17 10:05:24",
                "updated_at": "2017-09-17 10:08:50"
            }
        }
        </pre>

</div>

<div id="view_employee">

#### View an empoloyee details

To view an empoloyee record.

###### Request

<pre>     curl -X GET \
          'http://yii2-rest-api.dockerboxes.us/1/employees/view/9' \
          -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67"

    </pre>

###### Success Response

<pre>        {
            "status": 1,
            "data": {
                "id": 9,
                "name": "christy james",
                "email": "christy@gmail.com",
                "created_at": "2017-09-17 10:05:24",
                "updated_at": "2017-09-17 10:08:50"
            }
        }
        </pre>

</div>

<div id="delete_employee">

#### Delete an employee record

To Delete an employee record.  

###### Request

<pre>   curl -X DELETE \
          'http://yii2-rest-api.dockerboxes.us/1/employees/delete/9' \
          -H "X-Access-Token: 2dadd4bc51a15a41490cdce30383be67"
    </pre>

###### Success Response

<pre>        {
            "status": 1,
            "data": {
                "id": 9,
                "name": "christy james",
                "email": "christy@gmail.com",
                "created_at": "2017-09-17 10:05:24",
                "updated_at": "2017-09-17 10:08:50"
            }
        }
        </pre>

</div>

</div>