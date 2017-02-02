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

### Info

This method is used to retrieve info of an user.

```
api/user/info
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
    "username": "the username",
    "adminLevel": 0
  }
}
```

### Change the username

This method is used to change the username of an user.

```
api/user/change/username
```

##### Arguments

| Argument    | Description          |
| :---------- | :------------------- |
| token       | the short term token |
| newUsername | the new username     |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

### Change the password

This method is used to change the password of an user.

```
api/user/change/password
```

##### Arguments

| Argument    | Description          |
| :---------- | :------------------- |
| token       | the short term token |
| oldPassword | the old password     |
| newPassword | the new password     |

##### Response

```json
{
  "success": true,
  "data": {}
}
```

### Remove

This method is used to delete an user.

```
api/user/remove
```

##### Arguments

| Argument | Description          |
| :------- | :------------------- |
| token    | the short term token |
| password | the password         |

##### Response

```json
{
  "success": true,
  "data": {}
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

This method retrieves all booking of an user.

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
    "bookings": [
     	booking1,
       	booking1,
      	booking3
	]
  }
}
```

The response contains contains an array of [booking object](https://github.com/gaelfoppolo/locomotor/wiki/object-types#booking).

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

## Item

### Get

This method get an item in its full form.

```
api/item/get
```

##### Arguments

| Argument | Description                       |
| :------- | :-------------------------------- |
| token    | the short term token              |
| id       | the unique identifier of the item |

##### Response

```json
{
  "success": true,
  "data": {
    "item": theItem
  }
}
```

The response contains a [full item](https://github.com/gaelfoppolo/locomotor/wiki/object-types#full-version-1) object.

## Universe

### Get

This method get a fictionnal universe in its full form.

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
    "universe": theUniverse
  }
}
```

The response contains an [universe](https://github.com/gaelfoppolo/locomotor/wiki/object-types#universe) object.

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
     	category1,
  		category2,
      	category3
	]
  }
}
```

The response contains a model object, an array of [category's model](https://github.com/gaelfoppolo/locomotor/wiki/object-types#models-category).

## Unit

### Get-all

This method get all the units and their alternative forms.

```
api/unit/get-all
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
    "units": [
     	unit1,
  		unit2,
      	unit2
	]
  }
}
```

The response contains a units object, an array of [unit](https://github.com/gaelfoppolo/locomotor/wiki/object-types#unit).

## Search

This method allows users to search vehicles matching their criterias (flexibility).

```
api/search
```

##### Arguments

| Argument  | Description                              |
| :-------- | :--------------------------------------- |
| token     | the short term token                     |
| criterias | the array of criterias (see [criteria search](https://github.com/gaelfoppolo/locomotor/wiki/object-types#criteria-search)) |

##### Response

```json
{
  "success": true,
  "data": {
    "results": [
     	item1,
       	item2,
    	item3
    ]
  }
}
```

The response contains an array of [search result](https://github.com/gaelfoppolo/locomotor/wiki/object-types#search-result) object, a quick version of the item object. The max size of this array is 10.

## Ressource

#### Get

This method get a resource.

```
api/resource/get
```

##### Arguments

| Argument | Description                           |
| :------- | :------------------------------------ |
| token    | the short term token                  |
| id       | the unique identifier of the resource |

##### Response

```json
theFileRequested
```

The response contains the resource requested (binary).

#### Version

This method get the version of the resource.

```
api/resource/version
```

##### Arguments

| Arguments | Description                           |
| :-------- | :------------------------------------ |
| token     | the short term token                  |
| id        | the unique identifier of the resource |

##### Response

```json
{
  "success": true,
  "data": {
    "version": long
  }
}
```

## Administrator

### Authentification

This method authentifies the administrator and provide a short term token, used for others endpoints.

If the client already have a long term token, it can authentificate itself with it instead of asking the user to type in a password and a login.

```
api/admin/auth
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

### Vehicle

#### Add

This method allows administrators to add an item to the database.

```
api/admin/item/add
```

##### Arguments

| Argument | Description                              |
| :------- | :--------------------------------------- |
| token    | the short term token                     |
| item     | the item to add ([full version](https://github.com/gaelfoppolo/locomotor/wiki/object-types#full-version)*) |

_Note* : without the name of the categories and the name of the criterias._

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

This method allows administrators to retrieve all vehicle from the database, quickly, with few information.

```
api/admin/item/get-all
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
    "items": {
     	itemSoft1,
       	itemSoft2,
      	itemSoft3
	}
  }
}
```

The response contains an array of [light item](https://github.com/gaelfoppolo/locomotor/wiki/object-types#soft-version) object, a short version of the item object.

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