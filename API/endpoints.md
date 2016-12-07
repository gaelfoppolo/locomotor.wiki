# API endpoints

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
    "short-term-token": n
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
    "short-term-token": n
    "long-term-token": o,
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
    "short-term-token": n
    "long-term-token": o,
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
     	{...},
       	{...},
      	...
    ]
  }
}
```

The response contains a list of notifications objects.

## Booking

- [ ] todo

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
    "vehicles": [
     	{...},
       	{...},
      	...
    ]
  }
}
```

The response contains a list of vehicle objects.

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
    "universes": [
     	{...},
       	{...},
      	...
    ]
  }
}
```

The response contains a list of universe objects.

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
     	{...},
       	{...},
      	...
	]
  }
}
```

The response contains a model object.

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

#### 