# API endpoints

[TOC]

## User

### Authentification

This method authentifies the user and provide a short term token, used for others endpoints.

If the client already have a long term token, it can authentificate itself with it instead of asking the user to type in a password and a login.

```
api/user/auth
```

#### With a token

##### Arguments

| Argument | Description         |
| :------- | :------------------ |
| token    | the long term token |

##### Response

```json
{
  "success": true,
  "data": {
    "short-term-token": "NiIcCI6IkpXVCJ9.iOiIxMWRiOnRydWV9.5OrMcBabRMHrjoYZgeFONFh7HgQ"
  }
}
```

#### With login

##### Arguments

| Argument | Description  |
| :------- | :----------- |
| login    | the username |
| password | the password |

##### Response

```json
{
  "success": true,
  "data": {
    "short-term-token": "NiIcCI6IkpXVCJ9.iOiIxMWRiOnRydWV9.5OrMcBabRMHrjoYZgeFONFh7HgQ",
    "long-term-token": "eyJhbGciOiJIUzUxM.Im5hbWUiOiJKb2huIFBvdWV0.aFad-lpzdF6pW9i5fuO09",
  }
}
```

### Revoke

This method revokes an short term token. For example, call this to log out a user.

```
api/user/revoke
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

### Register

This method is used to create a new user.

```
api/user/register
```

##### Arguments

| Argument | Description  |
| :------- | :----------- |
| login    | the username |
| password | the password |

##### Response

```json
{
  "success": true,
  "data": {
    "short-term-token": "NiIcCI6IkpXVCJ9.iOiIxMWRiOnRydWV9.5OrMcBabRMHrjoYZgeFONFh7HgQ",
    "long-term-token": "eyJhbGciOiJIUzUxM.Im5hbWUiOiJKb2huIFBvdWV0.aFad-lpzdF6pW9i5fuO09",
  }
}
```

### Get notifications

This method is used to get all the pending notifications of the user.

```
api/user/get-notifications
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |

##### Response

```json
{
  "success": true,
  "data": {
    "notif": [
     	{},
       	{},
      	{}
    ]
  }
}
```

The response contains a list of notifications objects.

## Booking

### Get all

This method retrieve all booking of the user.

```
api/booking/get-all
```

#### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |

#### Response

```json
{
  "success": true,
  "data": {
    "bookingsLight": {
     	{...},
       	{...},
      	...
	}
  }
}
```

The response contains a list of light booking object, a short version of the booking object.

### Get

This method get a booking.

```
api/booking/get
```

##### Arguments

| Argument | Description                           |
| :------- | :------------------------------------ |
| token    | the short term token                  |
| id       | the unique identifier of the  booking |

##### Response

```json
{
  "success": true,
  "data": {
    "booking": {}
  }
}
```

The response contains a booking object.

### Add

This method add a booking.

```
api/booking/add
```

##### Arguments

| Argument  | Description                              |
| :-------- | :--------------------------------------- |
| token     | the short term token                     |
| id        | the unique identifier of the vehicle to book |
| startDate | the starting date of the booking         |
| endDate   | the ending date of the booking           |
| quantity  | the amount of vehicles to book           |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

### Remove

This method remove a booking.

```
api/booking/remove
```

##### Arguments

| Argument | Description                       |
| :------- | :-------------------------------- |
| token    | the short term token              |
| id       | the unique identifier of the book |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

## Vehicle

### Get

This method get a vehicle.

```
api/vehicle/get
```

##### Arguments

| Argument | Description                          |
| :------- | :----------------------------------- |
| token    | the short term token                 |
| id       | the unique identifier of the vehicle |

##### Response

```json
{
  "success": true,
  "data": {
    "vehicle": {}
  }
}
```

The response contains a vehicle object.

## Universe

### Get

This method get a fictionnal universe.

```
api/universe/get
```

##### Arguments

| Argument | Description                           |
| :------- | :------------------------------------ |
| token    | the short term token                  |
| id       | the unique identifier of the universe |

##### Response

```json
{
  "success": true,
  "data": {
    "universe": {}
  }
}
```

The response contains a universe object.

## Model

### Get

This method get the data model.

```
api/model/get
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |

##### Response

```json
{
  "success": true,
  "data": {
    "model": [
     	{
          "_id": "123456789abcdef" // custom _id created to allow linking to this sub document
          "name": "category's name", // always in lowercase and trimmed
          "criteria" : [
            {
              "_id": x, // custom _id created to allow linking to this sub document
              "name": "criteria's name", // always in lowercase and trimmed
              "question": "question to ask to the user", // trimmed
              "isComparable": true|false, // whether the criteria can be used for the comparison
              "itemType": number, // id of the vehicle criteria's type
              "userType": number, // id of the type the user will have to chose
              "universeType": number, // id of the universe
              "universe": ..., // depends on the universe type, see below
            }
  		  ]
		},
  		{
          ...
  		}
	]
  }
}
```

The response contains a model object. The `universe` field content structure depends on the `universeType`value. See [universe type values](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#universe-types-enum-values) and [types format](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#types-format).

## Search

This method allows users to search vehicles matching their criterias (flexibility).

```
api/search
```

##### Arguments

| Argument  | Description            |
| :-------- | :--------------------- |
| token     | the short term token   |
| criterias | the array of criterias |

##### Response

```json
{
  "success": true,
  "data": {
    "vehiclesLight": {
     	{...},
       	{...},
      	...
	}
  }
}
```

The response contains a list of light vehicle object, a short version of the vehicle object.

## Image

#### Get

This method get an image.

```
api/img/get
```

##### Arguments

| Argument | Description                        |
| :------- | :--------------------------------- |
| token    | the short term token               |
| id       | the unique identifier of the image |

##### Response

```json
{
  "success": true,
  "data": {
    "img": i
  }
}
```

The response contains an image (binary).

#### Version

This method get the version of the image.

```
api/img/version
```

##### Arguments

| Arguments | Description                        |
| :-------- | :--------------------------------- |
| token     | the short term token               |
| id        | the unique identifier of the image |

##### Response

```json
{
  "success": true,
  "data": {
    "version": i
  }
}
```

## Admin

### Vehicle

#### Add

This method allows administrators to add a vehicle to the database.

```
api/admin/vehicle/add
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |
| vehicle  | the vehicle to add   |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

#### Remove

This method allows administrators to remove a vehicle from the database.

*Note: users who booked this vehicle will receive a notification to warn them about this deletion.*

```
api/admin/vehicle/remove
```

##### Arguments

| Argument | Description                              |
| :------- | :--------------------------------------- |
| token    | the short term token                     |
| id       | the unique identifier of the vehicle to remove |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

#### Edit

This method allows administrators to edit a vehicle (description, criterias, etc.).

```
api/admin/vehicle/edit
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |
| vehicle  | the vehicle modified |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

#### Get all

This method allows administrators to retrieve all vehicle from the database.

```
api/admin/vehicle/get-all
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |

##### Response

```json
{
  "success": true,
  "data": {
    "vehiclesLight": {
     	{...},
       	{...},
      	...
	}
  }
}
```

The response contains a list of light vehicle object, a short version of the vehicle object.

### Universe

#### Add

This method allows administrators to add a fictionnal universe to the database.

```
api/admin/universe/add
```

##### Arguments

| Argument | Description                    |
| :------- | :----------------------------- |
| token    | the short term token           |
| universe | the fictionnal universe to add |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

#### Remove

This method allows administrators to remove a fictional universe from the database.

*Note: vehicles which belongs in this universe will also be remove.*

```
api/admin/universe/remove
```

##### Arguments

| Argument | Description                              |
| :------- | :--------------------------------------- |
| token    | the short term token                     |
| id       | the unique identifier of the fictionnal universe to remove |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

#### Edit

This method allows administrators to edit a fictionnal universe (description, etc.).

```
api/admin/universe/edit
```

##### Arguments

| Argument | Description                      |
| :------- | :------------------------------- |
| token    | the short term token             |
| universe | the fictionnal universe modified |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

#### Get all

This method allows administrators to retrieve all fictionnal universe from the database.

```
api/admin/universe/get-all
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |

##### Response

```json
{
  "success": true,
  "data": {
    "universes": {
     	{...},
       	{...},
      	...
	}
  }
}
```

The response contains a list of universe objects.

### Add notification

This method allows administrators to add a global notification, that will be display to all users.

```
api/admin/notification/add
```

##### Arguments

| Argument | Description            |
| :------- | :--------------------- |
| token    | the short term token   |
| message  | the message to display |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

###Image

#### Add

This method allows administrators to add an image to the database.

```
api/admin/img/add
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |
| img      | the image to add     |

##### Response

```json
{
  "success": true,
  "data": {
    "path": p
  }
}
```

The response contains the path of the stored image.

#### Remove

This method allows administrators to remove an image from the database.

```
api/admin/img/remove
```

##### Arguments

| Argument | Description                              |
| :------- | :--------------------------------------- |
| token    | the short term token                     |
| id       | the unique identifier of the image to remove |

##### Response

```json
{
  "success": true,
  "data": {}
}
```