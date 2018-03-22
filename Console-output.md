```C

+------------------------------------------------------------------+
 |  Mbed json example using jWrite and jRead.                       |
 |  Mbed-OS version: 5.7.5                                          |
 +------------------------------------------------------------------+
 |  Write some json using jWrite                                    |
 |  Using supplied jWriteControl                                    |
 |  See jWrite.h, #define JW_GLOBAL_CONTROL_STRUCT                  |
 +------------------------------------------------------------------+

jWrite - a JSON object example:

{
    "key": "value",
    "int": 1,
    "double": 1.234,
    "nullThing": null,
    "bool": true,
    "EmptyArray": [],
    "anArray": [
        "array one",
        2,
        1234.567,
        null,
        false,
        {
            "obj3_one": "one",
            "obj3_two": "two"
        },
        [
            0,
            1,
            2
        ]
    ],
    "EmptyObject": {},
    "anObject": {
        "msg": "object in object",
        "msg2": "object in object 2nd entry"
    },
    "ObjEntry": "This is the last one"
}

A JSON array example:

[
    "String value",
    1234,
    567.89012,
    true,
    null,
    {},
    {
        "key": "value",
        "key2": "value2"
    },
    [
        "Array in array",
        "the end"
    ]
]

Example error:

[
    "String value",
    1234,
    567.89012,
    true,
    null,
    {
        Error: tried to write Array value into Object at function call 8

 +------------------------------------------------------------------+
 |  Read some json using jRead                                      |
 |  Example from readme on Github                                   |
 +------------------------------------------------------------------+

Example Json to parse:
{
  "Company": "The Most Excellent Example Company",
  "Address": "Planet Earth",
  "Numbers":[
    { "Name":"Fred",   "Ident":12345 },
    { "Name":"Jim",    "Ident":"87654" },
    { "Name":"Zaphod", "Ident":"0777621" }
  ]
}


Read Numbers array
Numbers is of dataType: 2
Name: Fred, Ident: 12345
Name: Jim, Ident: 87654
Name: Zaphod, Ident: 777621

 +------------------------------------------------------------------+
 |  Read some json using jRead                                      |
 |  Some examples:                                                  |
 +------------------------------------------------------------------+

Example json:
 {
  "astring": "This is a string",
  "number1": 42,
  "number2":  -123.45,
  "anObject":{"one":1,"two":{"obj2.1":21,"obj2.2":22},"three":333},
  "anArray":[0, "one", {"two.0":20,"two.1":21}, 3, [4,44,444]],
  "isnull":null,
  "emptyArray":[],
  "emptyObject":{  },
  "yes": true,
  "no":  false
}

Query: ""
return: 0= Ok
 dataType = Object
 elements = 10
 bytelen  = 296
 value    = {
  "astring": "This is a string",
  "number1": 42,
  "number2":  -123.45,
  "anObject":{"one":1,"two":{"obj2.1":21,"obj2.2":22},"three":333},
  "anArray":[0, "one", {"two.0":20,"two.1":21}, 3, [4,44,444]],
  "isnull":null,
  "emptyArray":[],
  "emptyObject":{  },
  "yes": true,
  "no":  false
}

Query: "[1"
return: 1= JSON does not match Query
 dataType = Object
 elements = 0
 bytelen  = 0
 value    =

Query: "{'astring'"
return: 0= Ok
 dataType = String
 elements = 1
 bytelen  = 16
 value    = This is a string

Query: "{'number1'"
return: 0= Ok
 dataType = Number
 elements = 1
 bytelen  = 2
 value    = 42

Query: "{'number2'"
return: 0= Ok
 dataType = Number
 elements = 1
 bytelen  = 7
 value    = -123.45

Query: "{'anObject'"
return: 0= Ok
 dataType = Object
 elements = 3
 bytelen  = 53
 value    = {"one":1,"two":{"obj2.1":21,"obj2.2":22},"three":333}

Query: "{'anArray'"
return: 0= Ok
 dataType = Array
 elements = 5
 bytelen  = 50
 value    = [0, "one", {"two.0":20,"two.1":21}, 3, [4,44,444]]

Query: "{'isnull'"
return: 0= Ok
 dataType = null
 elements = 1
 bytelen  = 4
 value    = null

Query: "{'yes'"
return: 0= Ok
 dataType = Bool
 elements = 1
 bytelen  = 4
 value    = true

Query: "{'no'"
return: 0= Ok
 dataType = Bool
 elements = 1
 bytelen  = 5
 value    = false

Query: "{'missing'"
return: 5= Object key not found
 dataType = Error
 elements = 0
 bytelen  = 0
 value    =

Query: "{'anObject'{'two'"
return: 0= Ok
 dataType = Object
 elements = 2
 bytelen  = 25
 value    = {"obj2.1":21,"obj2.2":22}

Query: "{'anObject' {'two' {'obj2.2'"
return: 0= Ok
 dataType = Number
 elements = 1
 bytelen  = 2
 value    = 22

Query: "{'anObject'{'three'"
return: 0= Ok
 dataType = Number
 elements = 1
 bytelen  = 3
 value    = 333

Query: "{'anArray' [1"
return: 0= Ok
 dataType = String
 elements = 1
 bytelen  = 3
 value    = one

Query: "{'anArray' [2 {'two.1'"
return: 0= Ok
 dataType = Number
 elements = 1
 bytelen  = 2
 value    = 21

Query: "{'anArray' [4 [2"
return: 0= Ok
 dataType = Number
 elements = 1
 bytelen  = 3
 value    = 444

Query: "{'anArray' [999"
return: 10= Array element not found (bad index)
 dataType = Error
 elements = 0
 bytelen  = 0
 value    =

Empty array or object...
Query: "{'emptyArray'"
return: 0= Ok
 dataType = Array
 elements = 0
 bytelen  = 2
 value    = []

Query: "{'emptyObject'"
return: 0= Ok
 dataType = Object
 elements = 0
 bytelen  = 4
 value    = {  }

Return the key at a given index in an object...
Query: "{3"
return: 0= Ok
 dataType = Object key
 elements = 1
 bytelen  = 8
 value    = anObject

Query: "{'anObject' {1"
return: 0= Ok
 dataType = Object key
 elements = 1
 bytelen  = 3
 value    = two

Query: "{999"
return: 11= Object key not found (bad index)
 dataType = Error
 elements = 10
 bytelen  = 0
 value    =

Helper Functions...
  "number1"= 42
  "yes"    = 1
  "number2"= -123.450000
  "astring"= "This is a strin"

Queries on sub-elements and use of query parameters...
  "anArray": = [0, "one", {"two.0":20,"two.1":21}, 3, [4,44,444]]

  anArray[0] = 0
  anArray[1] = one
  anArray[2] = {"two.0":20,"two.1":21}
  anArray[3] = 3
  anArray[4] = [4,44,444]

  anArray[2] objectKey[1] = "two.1"

 +------------------------------------------------------------------+
 |  DONE!                                                           |
 +------------------------------------------------------------------+
```
