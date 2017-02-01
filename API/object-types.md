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
          	"unitID": unit,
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
|    unitID    | string  | unique identifier of the [unit](https://github.com/gaelfoppolo/locomotor/wiki/object-types#unit) |
|   universe   |    -    | Based on the value of `universeType`. See [types format](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#types-format) |

### Unit

A unit object contains all information about a unit and their alternative forms.

```json
{
	"_id": "123456789abcdef",
    "name": "name of the unit", 
    "alt" : [
    	{
        	"shortName": "u",
            "longName": "unit",
            "factor": x
        },
      	{},
      	{}
  	]
}
```

| Attribute |  Type  |               Description                |
| :-------: | :----: | :--------------------------------------: |
|    _id    | string |      unique identifier of the unit       |
|   name    | string |     always in lowercase and trimmed      |
|    alt    | array  |  the alternate form of the current unit  |
| shortName | string |          short name of the unit          |
| longName  | string |          long name of the unit           |
|  factor   | double | the factor (multiple) base on the base unit |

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

### Search result

The search result gives a quick glimpse of an item, after a search: name, universe, grade and the 5 best criterias characteristics (name and grade).

```json
{
	"name": "Item full name",
    "image": "url",
    "universe": "Universe's full name",
    "grade": 0.5153040274638176,
    "criterias": [
       {
         "name": "Criteria's full name",
         "grade": 94.56764
       },
       {},
       {}
    ]
}
```

| Attribute |  Type  |              Description              |
| :-------: | :----: | :-----------------------------------: |
|   name    | string |       the full name of the item       |
|   image   | string |           url of the image            |
| universe  | string | the full name of the item's universe  |
|   grade   | double |         the grade of the item         |
| criteria  | array  | the criterias of the current category |
|   name    | string |     the full name of the criteria     |
|   grade   | double |       the grade of the criteria       |

### Notifications

A notification object contains information about the user's notification.

```json
{
  "id": "01234",
  "message": "This is a message"
}
```

| Attribute |  Type  |               Description                |
| :-------: | :----: | :--------------------------------------: |
|    id     | string | the unique identifier of the notification |
|  message  | string |         the notification message         |

### Booking

A booking object contains information about the user's booking.

```json
{
	"_id": "123456789abcdef",
    "itemID": "234567891bcdefg",
    "itemName": "Full name",
    "itemImage": "url",
    "qt": 4,
    "startDate": 123456789,
    "endDate": 1234567890
}
```

| Attribute |  Type  |               Description                |
| :-------: | :----: | :--------------------------------------: |
|    _id    | string |     unique identifier of the booking     |
|  itemID   | string |   unique identifier of the item booked   |
| itemName  | string |         name of the item booked          |
| itemImage | string |             url of the image             |
|    qt     |  int   |           the quantity booked            |
| startDate |  long  | the start date of the booking (timestamp) |
|  endDate  |  long  | the end date of the booking (timestamp)  |

### Item

An item object contains information about the item.

#### Soft version

The soft version gives a partial view of an item.

```json
{
  	"_id": "123456789abcdef",
	"name": "Item full name",
    "image": "url",
    "universe": "Universe full name"
}
```

| Attribute |  Type  |            Description            |
| :-------: | :----: | :-------------------------------: |
|    _id    | string |   unique identifier of the item   |
|   name    | string |   the complete name of the item   |
|   image   | string |         url of the image          |
| universe  |  _id   | the complete name of the universe |

#### Full version

The full version gives a complete view of an item.

```json
{
  	"id": "123456789abcdef",
	"name": "Item full name",
    "image": "url",
    "universeID": "234567890bcdefg",
    "description": "Lorem ipsum",
    "categories": [
       {
         "categoryModel": "345678901cdefgh",
         "name": "Category full name",
         "criteria": [
           	{
              "criterionModel": "456789012cdefghi",
              "name": "Criteria full name",
              "value": {}
            },
           {},
           {}
           ]
       },
       {},
       {}
    ]
}
```

|   Attribute    |  Type  |               Description                |
| :------------: | :----: | :--------------------------------------: |
|       id       | string |      unique identifier of the item       |
|      name      | string |     always in lowercase and trimmed      |
|     image      | string |             url of the image             |
|    criteria    | array  |  the criterias of the current category   |
|   universeID   |  _id   | unique identifier of the universe of the item |
|  description   | string |     complete description of the item     |
|   categories   | array  |        the categories of the item        |
| categoryModel  | string | unique identifier of the category model  |
|      name      | string |     always in lowercase and trimmed      |
|    criteria    | array  |     the criterias of the categories      |
| criterionModel | string | unique identifier of the criteria model  |
|      name      | string |     always in lowercase and trimmed      |
|     value      |   -    | Based on the value of `userType` of the criteria's model. See [types format](https://github.com/gaelfoppolo/locomotor/wiki/types-format-in-DB#types-format) |

### Universe

An universe object contains information about the universe, giving a complete view of the object.

```json
{
  "_id": "123456789abcdef",
  "name": "Universe's full name",
  "description": "Lorem ipsum",
  "image": "url"
}
```

|  Attribute  |  Type  |             Description              |
| :---------: | :----: | :----------------------------------: |
|     id      | string |  unique identifier of the universe   |
|    name     | string |   always in lowercase and trimmed    |
| description | string | complete description of the universe |
|    image    | string |           url of the image           |