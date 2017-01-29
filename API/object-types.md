# Object types

These are the core objects you'll find, as part of API arguments or responses.

[TOC]

### Model's category

A model's category object contains all information about a category and their criterias.

```json
{
	"_id": "123456789abcdef",
    "name": "name of the category", 
    "criteria" : [
    	{
        	"_id": "234567891bcdefg",
            "name": "name of the criteria",
            "question": "Question to ask to the user",
            "isComparable": bool,
            "itemType": number, 
            "userType": number,
            "universeType": number,
            "universe": value,
        },
      	{},
      	{}
  	]
}
```

|  Attribute   |  Type   |               Description                |
| :----------: | :-----: | :--------------------------------------: |
|     _id      | string  | unique identifier of the category's model |
|     name     | string  |     always in lowercase and trimmed      |
|   criteria   |  array  |  the criterias of the current category   |
|     _id      |   _id   | unique identifier of the criteria's model |
|     name     | string  |     always in lowercase and trimmed      |
|   question   | string  |              always trimmed              |
| isComparable | boolean | whether the criteria can be used for the comparison |
|   itemType   | integer | See [item type enum](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#vehicle-types-enum-values) |
|   userType   | integer | See [user type enum](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#user-type-enum-values) |
| universeType | integer | See [universe type enum](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#universe-types-enum-values) |
|   universe   |    -    | Based on the value of `universeType`. See [types format](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#types-format) |

### Criteria search

A criteria search object contains all information about the user's selection.

```json
{
	"categoryId": "123456789abcdef",
	"criteria": [
		{
			"criterionId": "234567891bcdefg",
			"disableFlex": bool,
			"value": {}
		},
		{},
      	{}
	]
}
```

|  Attribute  |  Type   |               Description                |
| :---------: | :-----: | :--------------------------------------: |
| categoryId  | string  | unique identifier of the category's model |
|  criteria   |  array  |  the criterias of the current category   |
| criterionId | string  | unique identifier of the criteria's model |
| disableFlex | boolean | disable the flexibility for the criteria for comparison |
|    value    |    -    | Based on the value of `userType` of the criteria. See [types format](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#types-format) |

### Notifications

A notification object contains information about the user's notification.

```json
{
  "id": "01234",
  "message": "This is a message"
}
```

| Attribute | Type   | Description                              |
| :-------- | :----- | ---------------------------------------- |
| id        | string | the unique identifier of the notification |
| message   | string | the notification message                 |

### Booking

A booking object contains information about the user's booking.

#### Light version

```json

```

| Attribute | Type | Description |
| :-------- | :--- | ----------- |
| -         | -    | -           |

#### Full version

```json

```

| Attribute | Type | Description |
| :-------- | :--- | ----------- |
| -         | -    | -Booking    |

### Item

A item object contains information about the user's booking.

#### Light version

```json

```

| Attribute | Type | Description |
| :-------- | :--- | ----------- |
| -         | -    | -           |

#### Full version

```json

```

| Attribute | Type | Description |
| :-------- | :--- | ----------- |
| -         | -    | -           |