


# API Doc

|                |RequestType   |ENDPOINT
|----------------|-----------------|---------|
|Login           |POST             |/api/v1/user/login
|Register		 |POST	 		   |/api/v1/user/register
|Check Email availability| GET 	   | /api/v1/user/register/checkEmail/`email`
|Check Username availability| GET  | /api/v1/user/register/checkUsername/`username`
|Submit Score	 |POST			   |/api/v1/user/stats/put
|Get Average Score | GET           |/api/v1/user/stats/get
|Get Best Time 	 |GET			   |/api/v1/user/stats/getbesttime
|Get Times Played 	|GET		   |/api/v1/user/stats/gettimesplayed
|Reset Stats		|DELETE		   |/api/v1/user/stats/reset

## Login Endpoint

The Login endpoint requires a body in the following format:
```
{
	username: <username>,
	password: <password>
}
```

As a Callback you'll receive an access TOKENwhich needs to be included in the HTTP Header for every further request.

### posible Statuscodes:
|Status	|Description
|-------|----|
|200	|everything OK|
|400	|wrong Request-Body structure|
|500	|Internal Server Error|

### On Success (Code: 200):

```
{
	success: true,
	token: <token>
}
```
### Wrong Username or Password (Code: 200):

```
{
	success: false,
	message: "wrong username or password"
}
```

### Wrong Request Body (Code: 400):

```
{
	success: false,
	message: <error message>
}
```

### Internal Error (Code: 500):

```
{
	success: false,
	message: <error message>
}
```
## <a name="register"></a>Register Endpoint
The Register endpoint allows for easy User-Registration. Required are the [Email Availability Check](#emailCheck]) and the [Username Availability Check](#usernameCheck) which both return statuscodes. These Statuscodes need to be included to the body of the call.

Register body format:
```
{
	user_available: <boolean>,  //CALLBACK of checkUsername
	email_available: <boolean>, //CALLBACK of checkEmail
	username: <username>,	//MIN 3 MAX 15
	password: <password,	//MIN 5 MAX 30
	email: <email-address>,
	first_name: <first_name>, //MIN 2 MAX 15
	last_name: <last_name>,	//MIN 2 MAX 15
	birth_date: <birth_date> //YYYY-MM-DD
}
```
As a Callback you'll receive an access TOKEN which needs to be included in the HTTP Header for every further request.


### posible Statuscodes:
|Status	|Description
|-------|----|
|200	|everything OK|
|400	|wrong Request-Body structure|
|403	|request sent with taken username or email|
|500	|Internal Server Error|

### On Success (Code: 200):

```
{
	success: true,
	token: <token>
}
```

### Wrong Request Body (Code: 400):

```
{
	success: false,
	message: <error message>
}
```
### Taken Username or Email (Code: 403):

```
{
	success: false,
	message: "usernaem or password unavailable"
}
```

### Internal Error (Code: 500):

```
{
	success: false,
	message: <error message>
}
```
## <a name="emailCheck"></a> Check Email availability Endpoint
This Endpoint should be called when creating a user to let him know if his chosen email-address is available. As an awnser you will receive following return bodys:

### Username Available (Code: 200):
```
{
	success: true,
	available: true,
	message: "available"
}
```

### Username Unavailable (Code: 200):
```
{
	success: true,
	available: false,
	message: "not available"
}
```

The received status code needs to be included into the [Register Request](#register).
## <a name="usernameCheck"></a> Check Username availability Endpoint
This Endpoint should be called when creating a user to let him know if his chosen username is available. As an awnser you will receive following return bodys:

### Email Available (Code: 200):
```
{
	success: true,
	available: true,
	message: "available"
}
```

### Email Unavailable (Code: 200):
```
{
	success: true,
	available: false,
	message: "not available"
}
```

## Submit Score 

This is one of the Endpoints were the TOKEN needs to be included in the request header. At the moment it only supports basic won/loss and time support but with more already in the works.

### Header:
`token: <token>`

### Body:


```
{
	won: <boolean>,
	time: <time>
}
```
### Successfully added (Code: 200):

```
{
	success: true,
	message: "successfully added"
}
```

### No TOKEN provided (Code: 400)
```
{
	success: false,
	message: "no token provided"
}
```

### Wrong Request Body (Code: 400):

```
{
	success: false,
	message: <error message>
}
```
### Invalid TOKEN (Code: 401)

```
{
	success: false,
	message: "Failed to authenticate token"
}
```

## Retrieve  Average Score

In this Endpoint the TOKEN needs to be included aswell. At the moment it only supports retrieving average stats with more advanced option to come.

### Header:
`token: <token>`


### Successfully added (Code: 200):

```
{
	success: true,
	won: <win percentage>,
	time: <avg time needed>
}
```

### No TOKEN provided (Code: 400)
```
{
	success: false,
	message: "no token provided"
}
```
### Invalid TOKEN (Code: 401)

```
{
	success: false,
	message: "Failed to authenticate token"
}
```

## Get Best Time

In this Endpoint the TOKEN needs to be included aswell. At the moment it only supports retrieving average stats with more advanced option to come.

### Header:
`token: <token>`


### Successfully added (Code: 200):

```
{
	success: true,
	time: <best time>
}
```

### No TOKEN provided (Code: 400)
```
{
	success: false,
	message: "no token provided"
}
```
### Invalid TOKEN (Code: 401)

```
{
	success: false,
	message: "Failed to authenticate token"
}
```

## Get Times Played

In this Endpoint the TOKEN needs to be included aswell. At the moment it only supports retrieving average stats with more advanced option to come.

### Header:
`token: <token>`


### Successfully added (Code: 200):

```
{
	success: true,
	played: <times played>
}
```

### No TOKEN provided (Code: 400)
```
{
	success: false,
	message: "no token provided"
}
```
### Invalid TOKEN (Code: 401)

```
{
	success: false,
	message: "Failed to authenticate token"
}
```

## Reset Stats

In this Endpoint the TOKEN needs to be included aswell. At the moment it only supports retrieving average stats with more advanced option to come.

### Header:
`token: <token>`


### Successfully deleted(Code: 200):

```
{
	success: true,
	message: "successfully deleted"
}
```

### No TOKEN provided (Code: 400)
```
{
	success: false,
	message: "no token provided"
}
```
### Invalid TOKEN (Code: 401)

```
{
	success: false,
	message: "Failed to authenticate token"
}
```





