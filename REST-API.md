#### Table of Contents
<!-- TOC depthFrom:2 -->
- [0. Create Content](#0-create-content)
- [1. Create Content Links](#1-create-content-links)
- [2. Get All Content](#2-get-all-content)
- [3. Get Content By Id](#3-get-content-by-id)
- [4. Get Links By Content Id](#4-get-links-by-content-id)
- [5. Get Content By Search Results](#5-get-content-by-search-results)
- [6. Update Content](#6-update-content)
- [7. Update Content Links](#7-update-content-links)
- [8. Delete Content](#8-delete-content)
- [9. Create Link](#9-create-link)
- [10. Get All Links](#10-get-all-links)
- [11. Get Link By Id](#11-get-link-by-id)
- [12. Get Links By Content Search Results](#12-get-links-by-content-search-results)
- [13. Update Link](#13-update-link)
- [14. Delete Link](#14-delete-link)
- [15. Get Log](#15-get-log)
- [16. Get Metrics](#16-get-metrics)
- [17. Create Module](#17-create-module)
- [18. Get All Modules](#18-get-all-modules)
- [19. Get Module By Id](#19-get-module-by-id)
- [20. Get All Root Modules](#20-get-all-root-modules)
- [21. Get Children By Module Id](#21-get-children-by-module-id)
- [22. Get Links By Module Id](#22-get-links-by-module-id)
- [23. Get ReqLinks By Module Id](#23-get-reqlinks-by-module-id)
- [24. Update Module](#24-update-module)
- [25. Delete Module](#25-delete-module)
- [26. Create ReqLink](#26-create-reqlink)
- [27. Get All ReqLinks](#27-get-all-reqlinks)
- [28. Get ReqLink By Id](#28-get-reqlink-by-id)
- [29. Get ReqLinks By Content Search Results](#29-get-reqlinks-by-content-search-results)
- [30. Update ReqLink](#30-update-reqlink)
- [31. Delete ReqLink](#31-delete-reqlink)
- [32. Create Request](#32-create-request)
- [33. Create Request Links](#33-create-content-links)
- [34. Get All Requests](#34-get-all-content)
- [35. Get Request By Id](#35-get-content-by-id)
- [36. Get Links By Request Id](#36-get-links-by-content-id)
- [37. Get Requests By Search Results](#37-get-content-by-search-results)
- [38. Update Request](#38-update-content)
- [39. Update Request Links](#39-update-content-links)
- [40. Delete Request](#40-delete-content)
<!-- /TOC -->

# 0. Create Content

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

# 1. Create Content Links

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

# 2. Get All Content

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

# 3. Get Content By Id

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

# 4. Get Links By Content Id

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

# 5. Get Content By Search Results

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

# 6. Update Content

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

# 7. Update Content Links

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

# 8. Delete Content

Delete a Specific Content

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>

***

# 9. Create Link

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

# 10. Get All Links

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

# 11. Get Link By Id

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

# 12. Get Links By Content Search Results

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

# 13. Update Link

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

# 14. Delete Link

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

# 15. Get Log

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

# 16. Get Metrics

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

# 17. Create Module

Delete a Specific Content

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>

***

# 18. Get All Modules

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
# 19. Get Module By Id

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

# 20. Get All Root Modules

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

# 21. Get Children By Module Id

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

# 22. Get Links By Module Id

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

# 23. Get ReqLinks By Module Id]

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

# 24. Update Module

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

# 25. Delete Module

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

# 26. Create ReqLink

Delete a Specific Content

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>

***

# 27. Get All ReqLinks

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
# 28. Get ReqLink By Id]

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

# 29. Get ReqLinks By Content Search Results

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

## 30. Update ReqLink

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

# 31. Delete ReqLink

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

# 32. Create Request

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

# 33. Create Request Links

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

# 34. Get All Requests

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

# 35. Get Request By Id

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

# 36. Get Links By Request Id

Delete a Specific Content

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>

***

# 37. Get Requests By Search Results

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

# 38. Update Request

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

# 39. Update Request Links

Delete a Specific Content

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>

***

# 40. Delete Request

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