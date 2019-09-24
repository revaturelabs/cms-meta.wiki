# Create a new Content Object

Create a new Content Object

**URL** : `/content`

**Method** : `POST`

**URL Params** : None

**Data Params**

```json
{
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "links": ["<Link Objects>"]
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 
```json
{
    "id": "[integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "links": ["<Link Objects>"]
}
```

***

# Create Links For a Specific Content

Create new Links Connecting a given Content to Modules

**URL** : `/content/{id}/links`

**Method** : `POST`

**URL Params** : `{id} = [integer]`

**Data Params** : 

(This example is a JSON array with only one Link Object)
```json
[
    {
        "content": {
            "id": "[integer]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": ["<Module Objects>"]
        },
        "affiliation": "[String]"
    }
]
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

(This example is a JSON array with only one Link Object)
```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "links": ["<Link Objects>"]
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": ["<Module Objects>"]
        },
        "affiliation": "[String]"
    }
]
```

***

# Get all Content

Get all Content from the database

**URL** : `/content`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

(This example is a JSON array with only one Content Object)
```json
[
    {
        "id": "[integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "links": ["<Link Objects>"]
    }
]
```

***

# Get a specific Content

Get a specific Content from the database

**URL** : `/content/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "links": ["<Link Objects>"]
}
```

***

# Get Links by a specific Content

Get all Links that contain a specific Content

**URL** : `/content/{id}/links`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

(This example is a JSON array with only one Link Object)
```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "links": ["<Link Objects>"]
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": ["<Module Objects>"]
        },
        "affiliation": "[String]"
    }
]
```

***

# Get a Set of Content by Title, Format, and/or Modules

Get a specific Content from the database

**URL** : `/content?title={title}&format={format}&modules={moduleIds}`

**Method** : `GET`

**URL Params** : 

`{title} = [String]`<br/>
`{format} = [String]`<br/>
`{moduleIds} = [String of comma separated integers]` (example: "1,2,3,4")

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

(This example is a JSON array with only one Content Object)
```json
[
    {
        "id": "[positive integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "links": ["<Link Objects>"]
    }
]
```

***

# Update Content

Update and existing Content Object

**URL** : `/content/{id}`

**Method** : `PUT`

**URL Params** : `{id} = [integer]`

**Data Params**

```json
{
    "id": "[integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 
```json
{
    "id": "[integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
}
```

***

# Delete a Specific Content

Delete a Specific Content

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>

***

# Create a Link

Create a Link

**URL** : `/links`

**Method** : `POST`

**URL Params** : None

**Data Params**
```json
{
    "content": {
        "id": "[integer id of content]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "links": ["<Link Objects>"]
    },
    "module": {
        "id": "[integer id of module]",
        "subject": "[String]",
        "created": "[long]",
        "parents": ["<Module Objects>"]
    },
    "affiliation": "[String]"
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

(This example is a JSON array with only one Content Object)
```json
[
    {
        "id": "[positive integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "links": ["<Link Objects>"]
    }
]
```

***

# Get Content by Id

Get a specific Content from the database

**URL** : `/content/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[positive integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "links": ["<Link Objects>"]
}
```

***

# Get Links by Content Id

Get all Links that contain a given Content

**URL** : `/content/{id}/links`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

(This example is a JSON array with only one Link Object)
```json
[
    {
        "id": "[integer id of link]",
        "content": {
            "id": "[integer id of content]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "links": ["<Link Objects>"]
        },
        "module": {
            "id": "[integer id of module]",
            "subject": "[String]",
            "created": "[long]",
            "parents": ["<Module Objects>"]
        },
        "affiliation": "[String]"
    }
]
```

***

# Get Content by Title, Format, and/or Modules

Get a specific Content from the database

**URL** : `/content?title={title}&format={format}&modules={moduleIds}`

**Method** : `GET`

**URL Params** : 

`{title} = [String]`<br/>
`{format} = [String]`<br/>
`{moduleIds} = [String of comma separated integers]` (example: "1,2,3,4")

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[positive integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "links": ["<Link Objects>"]
}
```

***


