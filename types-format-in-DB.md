# Types format in the DB

All the types format are shown in JSON. Be aware that the DB does not represent them the exact same way.

## categoryModel collection

```json
{
  "name": "category's name", // always in lowercase and trimmed
  "criteria" : [
    {
      "_id": x, // custom _id created to allow linking to this sub document
      "name": "criteria's name", // always in lowercase and trimmed
      "question": "Question to ask to the user", // trimmed
      "isComparable": true|false, // wether the criteria can be used for the comparison
      "unit": unitID, // id of the unit to use. 0 if no unit is used
      "itemType": number, // id of the vehicle criteria's type
      "userType": number, // id of the type the user will have to chose
      "universeType": number, // id of the universe
      "universe": ..., // cf. universeType. It depends on the universe type
    }
  ]
}
```



## Types format

### Integer

```json
"universe": x, // integer's value. Numeric on 64b
```

### Floating point

```json
"universe": x, // floating point value. Using IEEE-754 on 64b
```

### Integer interval

```json
"universe" : {
  "min": x, // lower bound value. numeric on 64b
  "max": y, // upper bound value. numeric on 64b
}
```

### Floating point interval

```json
"universe": {
  "min": x, // lower bound value. Using IEEE-754 on 64b
  "max": y, // upper bound value. Using IEEE-754 on 64b
}
```

### Boolean

```json
"universe": null // no universe when the type is a boolean
```

### String list

```json
"universe": [
    {
      "id": x, // A unique ID representing this string
      "name": "name" // the string
    }
]
```

### Weighted string list

```json
"universe": {
  "min": x, // the lowest weight of all this universe's strings
  "max": y, // the highest wieght of all this universe's strings
  "values": [
    {
      "value": n, // weight linked to this value
      "name": "string name"
    },
    ...
  ]
}
```

### Tree

```json
"universe": {
  "value": "name of the node or the leaf", // lowercase & trimmed
  "id": x, // an unique ID for this node/leaf
  "children": [ // undefined children amount
    {
      "value": "name of the node or the leaf",
      "id": n, // an unique ID for this node/leaf
      "children": [...], // recursive structure...
    }
  ]
}
```

### Liste d'entiersIntegers list

```json
"universe": [x, y, z, ...] // value for each entry of the integer list
```

### Integer tree

```json
"universe": {
  "value": n, // numeric value
  "children": [
    {
      "value": id,
      "children": [...], // recursive structure
    }
  ]
}
```



### All the existing types

0. **Integer** - Type.INTEGER
1. **Float** - Type.FLOAT
2. **Boolean** - Type.BOOLEAN
3. **Integer interval** - Type.INTEGER_INTERVAL
4. **Float interval** - Type.FLOAT_INTERVAL
5. **String list** - Type.STRING_LIST
6. **Weighted string list** - Type.WEIGHTED_STRING_LIST
7. **Tree** - Type.TREE
8. **Integer list** - Type.INTEGER_LIST
9. **Integer tree** - Type.INTEGER_TREE

### Universe types enum values

* 2. **Boolean** - UniverseType.BOOLEAN

- 3. **Integer interval** - UniverseType.INTEGER_INTERVAL
- 4. **Float interval** - UniverseType.FLOAT_INTERVAL
- 5. **String list** - UniverseType.STRING_LIST
- 6. **Weighted string list** - UniverseType.WEIGHTED_STRING_LIST
- 7. **Tree** - UniverseType.TREE

### Vehicle types enum values

- 0. **Integer** - ItemType.INTEGER
- 1. **Float** - ItemType.FLOAT
- 2. **Boolean** - ItemType.BOOLEAN
- 3. **Integer interval** - ItemType.INTEGER_INTERVAL
- 4. **Float interval** - ItemType.FLOAT_INTERVAL
- 8. **Integer list** - ItemType.INTEGER_LIST
- 9. **Integer tree** - ItemType.INTEGER_TREE

### User type enum values

- 2. **Boolean** - UserType.BOOLEAN
- 3. **Integer interval** - UserType.INTEGER_INTERVAL
- 4. **Float interval** - UserType.FLOAT_INTERVAL
- 5. **String list** - UserType.STRING_LIST
- 6. **Weighted string list** - UserType.WEIGHTED_STRING_LIST
- 7. **Tree** - UserType.TREE

## units collection

Units used to tag some values (integer interval, float interval, integer, float only)

```json
{
  "unitname": "Name caracterizing the unit", // lowercase & trimmed, example : distance
  "alt": [
    {
      "name": "short name of the unit", // trimmed (for ex. "m" for the meters)
      "longname": "long name of the unit", // for example "meter%s"
      "factor": x, // floating point value representing the unit's value based on the base unit (often the SI unit)
    }
  ]
}
```



## universes collection

List of all the existing universes

```json
{
  "name": "Name of the universe", // trimed. Case sensitive
  "description": "Detailed description of the universe", // trimmed, case sensistive
  "image": "url/to/the/image"
}
```



## items collection

```json
{
  "name": "name of the item", // trimmed, case sensitive
  "universe": universeID, // name of the universe to which is linked the item
  "description": "detailed description of the item", // trimmed, case sensitive
  "image": "url/to/the/image",
  "categories": [
    {
      "categoryModel": categoryModelID, // ID of the linked category in the model
      "criteria": [
        {
          "criterionModel": criterionModelID, // custom criterion ID
          "value": ... // cf. the types defined above
        }
      ]
    }
  ]
}
```


## users collection

```json
{
  "pseudo": "user pseudo", // trimmed, lowercase
  "password": "***", // hashed and salted password
  "salt": "xxxx", // salt used for the password (in case of mongoDB, the document _id can be used instead)
  "isAdmin": true|false, // Wether the user has admin rights
  "notifications": [
    {
      "message": "message" | _id, // If a general message, only the _id
      "isGeneral": true|false
    }
  ],
  "booking": [
    "itemid": _id, // id of the vehicle linked to this reservation
    "startDate": Date, // starting date of the booking
    "endDate": Date, // ending date of the booking
    "quantity": n, // amount of booked vehicles    
  ]
}
```



## generalMessages collection

```json
{
  "message": "the general message" // when messages/notifications must be broadcasted, prevent the message to be duplicated for all the users
}
```