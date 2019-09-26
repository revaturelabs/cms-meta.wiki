Important Notes: 

* For simplicity, we only display one object inside of a JSON Array

* 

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
- [29. Get ReqLinks By Request Search Results](#29-get-reqlinks-by-request-search-results)
- [30. Update ReqLink](#30-update-reqlink)
- [31. Delete ReqLink](#31-delete-reqlink)
- [32. Create Request](#32-create-request)
- [33. Create Request Links](#33-create-content-links)
- [34. Get All Requests](#34-get-all-content)
- [35. Get Request By Id](#35-get-content-by-id)
- [36. Get ReqLinks By Request Id](#36-get-reqlinks-by-content-id)
- [37. Get Requests By Search Results](#37-get-content-by-search-results)
- [38. Update Request](#38-update-content)
- [39. Update Request Links](#39-update-content-links)
- [40. Delete Request](#40-delete-content)
<!-- /TOC -->

# 0. Create Content

Create a new Content object

**URL** : `/content`

**Method** : `POST`

**URL Params** : None

**Data Params** : 

```json
{
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "links": [
        {
            "module": {
                "id": "[Integer]"
            }, 
            "affiliation": "[String]"
        }
    ]
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** :

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "dateCreated": "[long]",
    "lastModified": "[long]",
    "links": [
        {
            "id": "[integer]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreated": "[long]",
                "lastModified": "[long]"
            },
            "module": {
                "id": "[integer]",
                "subject": "[String]",
                "created": "[long]",
                "parents": [
                    "<Module Array>"
                ]
            },
            "affiliation": "[String]"
        }
    ]
}
```

***

# 1. Create Content Links

Create new Links Connecting a given Content to Modules.

**URL** : `/content/{id}/links`

**Method** : `POST`

**URL Params** : `{id} = [integer]`

**Data Params** :

```json
[
    {
        "content": {
            "id": "[Integer]"
        },
        "module": {
            "id": "[integer]"
        }, 
        "affiliation": "[String]"
    }
]
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        },
        "affiliation": "[String]"
    }
]
```

***

# 2. Get All Content

Get all Content from the database.

**URL** : `/content`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreated": "[long]",
        "lastModified": "[long]",
        "links": [
            {
                "id": "[integer]",
                "content": {
                    "id": "[Integer]",
                    "title": "[String]",
                    "format": "[String]",
                    "description": "[String]",
                    "url": "[String]",
                    "dateCreated": "[long]",
                    "lastModified": "[long]"
                },
                "module": {
                    "id": "[integer]",
                    "subject": "[String]",
                    "created": "[long]",
                    "parents": [
                        "<Module Array>"
                    ]
                },
                "affiliation": "[String]"
            }
        ]
    }
]
```

***

# 3. Get Content By Id

Get a specific Content from the database.

**URL** : `/content/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "dateCreated": "[long]",
    "lastModified": "[long]",
    "links": [
        {
            "id": "[integer]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreated": "[long]",
                "lastModified": "[long]"
            },
            "module": {
                "id": "[integer]",
                "subject": "[String]",
                "created": "[long]",
                "parents": [
                    "<Module Array>"
                ]
            },
            "affiliation": "[String]"
        }
    ]
}
```

***

# 4. Get Links By Content Id

Get all Links that contain a specific Content.

**URL** : `/content/{id}/links`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        },
        "affiliation": "[String]"
    }
]
```

***

# 5. Get Content By Search Results

Get a set of content based on a given set of query parameters. If a parameter is set to empty string, it is not used in the search.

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

```json
[
    {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreated": "[long]",
        "lastModified": "[long]",
        "links": [
            {
                "id": "[integer]",
                "content": {
                    "id": "[Integer]",
                    "title": "[String]",
                    "format": "[String]",
                    "description": "[String]",
                    "url": "[String]",
                    "dateCreated": "[long]",
                    "lastModified": "[long]"
                },
                "module": {
                    "id": "[integer]",
                    "subject": "[String]",
                    "created": "[long]",
                    "parents": [
                        "<Module Array>"
                    ]
                },
                "affiliation": "[String]"
            }
        ]
    }
]
```

***

# 6. Update Content

Update and existing Content Object.

**URL** : `/content/{id}`

**Method** : `PUT`

**URL Params** : `{id} = [integer]`

**Data Params** :

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "dateCreated": "[long]",
    "lastModified": "[long]",
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "url": "[String]",
    "dateCreated": "[long]",
    "lastModified": "[long]",
}
```

***

# 7. Update Content Links

Update a set of Links that contain a given Content.

**URL** : `/content/{id}/links`

**Method** : `POST`

**URL Params** : `{id} = [integer]`

**Data Params** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        },
        "affiliation": "[String]"
    }
]
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        },
        "affiliation": "[String]"
    }
]
```

***

# 8. Delete Content

Delete a specific Content.

**URL** : `/content/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : None

***

# 9. Create Link

Create a Link

**URL** : `/links`

**Method** : `POST`

**URL Params** : None

**Data Params** : 

```json
{
    "content": {
        "id": "[Integer]",

    },
    "module": {
        "id": "[integer]",
    }, 
    "affiliation": "[String]"
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    }, 
    "affiliation": "[String]"
}
```

***

# 10. Get All Links

Get all links.

**URL** : `/content`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }, 
        "affiliation": "[String]"
    }
]
```

***

# 11. Get Link By Id

Get a specific Link by id.

**URL** : `/link/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    },
    "affiliation": "[String]"
}
```

***

# 12. Get Links By Content Search Results

Get a set of Links based on a given set of query parameters filtering out Content. If a parameter is set to empty string, it is not used in the search.

**URL** : `/links?title={title}&format={format}&modules={moduleIds}`

**Method** : `GET`

**URL Params** : 

`{title} = [String]`<br/>
`{format} = [String]`<br/>
`{moduleIds} = [String of comma separated integers]` (example: "1,2,3,4")

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        },
        "affiliation": "[String]"
    }
]
```

***

# 13. Update Link

Update a Link.

**URL** : `/links/{id}`

**Method** : `PUT`

**URL Params** : `{id} = [integer]

**Data Params** : 

```json
{
    "id": "[integer]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    },
    "affiliation": "[String]"
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    },
    "affiliation": "[String]"
}
```

***

# 14. Delete Link

Delete a specific Link.

**URL** : `/links/{id}`

**Method** : `DELETE`

**URL Params** : {id} = [integer]

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : None

***

# 15. Get Log

Get pipe build log

**URL** : `/log`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : The Pipe Build Log

***

# 16. Get Metrics

Get metrics of the Modules and content in the database.

**URL** : `/metrics/{timeframe}`

**Method** : `POST`

**URL Params** : {timeframe} = [long]

**Data Params** : Map<String, Object> filter

## Success Response

**Code** : `200 OK`<br/>
**Content** :  MetricsData Object

***

# 17. Create Module

Create a Module.

**URL** : `/modules`

**Method** : `POST`

**URL Params** : None

**Data Params** : 

```json
{
    "subject": "[String]",
    "parents": [
        {
            "id": "[Integer]"
        }
    ]
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "subject": "[String]",
    "created": "[long]",
    "parents": [
        "<Module Array>"
    ]
}
```

***

# 18. Get All Modules

Get all of the Modules

**URL** : `/modules`

**Method** : `GET`

**URL Params** : NONE

**Data Params** : NONE

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[Integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ],
        "children": [
            "<Module Array>"
        ],
        "links": [
            "<Link Array>"
        ],
        "reqLinks": [
            "<ReqLink Array>"
        ]
    }
]
```

***
# 19. Get Module By Id

Get a Module by id.

**URL** : `/modules/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "subject": "[String]",
    "created": "[long]",
    "parents": [
        "<Module Array>"
    ],
    "children": [
        "<Module Array>"
    ],
    "links": [
        "<Link Array>"
    ],
    "reqLinks": [
        "<ReqLink Array>"
    ]
}
```

***

# 20. Get All Root Modules

Get all Modules without any parents.

**URL** : `/modules/roots`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[Integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ],
        "children": [
            "<Module Array>"
        ],
        "links": [
            "<Link Array>"
        ],
        "reqLinks": [
            "<ReqLink Array>"
        ]
    }
]
```

***

# 21. Get Children By Module Id

Get the children of a Module.

**URL** : `/modules/{id}/children`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[Integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ],
        "children": [
            "<Module Array>"
        ],
        "links": [
            "<Link Array>"
        ],
        "reqLinks": [
            "<ReqLink Array>"
        ]
    }
]
```

***

# 22. Get Links By Module Id

Get all Links that contain a Module

**URL** : `/modules/{id}/links`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***

# 23. Get ReqLinks By Module Id

Get all ReqLinks that contain a given Module.

**URL** : `/modules/{id}/req-links`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***

# 24. Update Module

Update a Module.

**URL** : `/modules/{id}`

**Method** : `PUT`

**URL Params** : `{id} = [integer]`

**Data Params** :

```json
{
    "id": "[Integer]",
    "subject": "[String]",
    "created": "[long]",
    "parents": [
        "<Module Array>"
    ]
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "subject": "[String]",
    "created": "[long]",
    "parents": [
        "<Module Array>"
    ]
}
```

***

# 25. Delete Module

Delete a Module. No type means delete the Module and nothing else. Type = all --> delete the Module and any Content that has an association with it. Type = unique --> delete the Module and any Content that has an association with it and no other module.

**URL** : `/modules/{id}?type={type}`

**Method** : `DELETE`

**URL Params** : 

Required : `{id} = [integer]`<br/>
Optional : `{type} = "all" or "unique"`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : None

***

# 26. Create ReqLink

Create a ReqLink.

**URL** : `/req-links`

**Method** : `POST`

**URL Params** : None

**Data Params** : 

```json
{
    "request": {
        "id": "[Integer]"
    },
    "module": {
        "id": "[integer]"
    }
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "request": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreate": "[long]",
            "lastModified": "[long]"
        },
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    }
}
```

***

# 27. Get All ReqLinks

Get all the ReqLinks

**URL** : `/req-links`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***
# 28. Get ReqLink By Id

Get a ReqLink by id.

**URL** : `/req-links/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "request": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreate": "[long]",
            "lastModified": "[long]"
        },
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    }
}
```

***

# 29. Get ReqLinks By Request Search Results

Get a set of ReqLinks based on a given set of query parameters filtering out content. If a parameter is set to empty string, it is not used in the search.

**URL** : `/req-links?title={title}&format={format}&modules={moduleIds}`

**Method** : `GET`

**URL Params** : 

`{title} = [String]`<br/>
`{format} = [String]`<br/>
`{moduleIds} = [String of comma separated integers]` (example: "1,2,3,4")

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***

## 30. Update ReqLink

Update a ReqLink

**URL** : `/req-link/{id}`

**Method** : `PUT`

**URL Params** : `{id} = [integer]`

**Data Params** : 

```json
{
    "id": "[integer]",
    "request": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreate": "[long]",
            "lastModified": "[long]"
        },
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    }
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[integer]",
    "request": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreate": "[long]",
            "lastModified": "[long]"
        },
        "dateCreated": "[long]",
        "lastModified": "[long]"
    },
    "module": {
        "id": "[integer]",
        "subject": "[String]",
        "created": "[long]",
        "parents": [
            "<Module Array>"
        ]
    }
}
```

***

# 31. Delete ReqLink

Delete a ReqLink.

**URL** : `/req-link/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : None

***

# 32. Create Request

Create a request

**URL** : `/requests`

**Method** : `POST`

**URL Params** : None

**Data Params** : 

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "content": {
        "id": "[Integer]"
    },
    "reqLinks": [
    	"<ReqLink Array>"	
    ]
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** :

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreate": "[long]",
        "lastModified": "[long]"
    },
    "dateCreated": "[long]",
    "lastModified": "[long]",
    "reqLinks": [
    	"<ReqLink Array>"	
    ]
}
```

***

# 33. Create Request Links

Create ReqLinks for a request

**URL** : `/requests/{id}/req-links`

**Method** : `POST`

**URL Params** : `{id} = [integer]`

**Data Params** : 

```json
[
    {
        "request": {
            "id": "[Integer]"
        },
        "module": {
            "id": "[integer]"
        }
    }
]
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***

# 34. Get All Requests

Get all the requests

**URL** : `/requests`

**Method** : `GET`

**URL Params** : None

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreate": "[long]",
            "lastModified": "[long]"
        },
        "dateCreated": "[long]",
        "lastModified": "[long]",
        "reqLinks": [
            "<ReqLink Array>"
        ]
    }
]
```

***

# 35. Get Request By Id

Get a request by id

**URL** : `/requests/{id}`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreate": "[long]",
        "lastModified": "[long]"
    },
    "dateCreated": "[long]",
    "lastModified": "[long]",
    "reqLinks": [
    	"<ReqLink Array>"	
    ]
}
```

***

# 36. Get ReqLinks By Request Id

Get all ReqLinks that contain a given request.

**URL** : `/request/{id}/req-links`

**Method** : `GET`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***

# 37. Get Requests By Search Results

Get a set of requests based on a given set of query parameters. If a parameter is set to empty string, it is not used in the search.

**URL** : `/requests?title={title}&format={format}&modules={moduleIds}`

**Method** : `GET`

**URL Params** : 

`{title} = [String]`<br/>
`{format} = [String]`<br/>
`{moduleIds} = [String of comma separated integers]` (example: "1,2,3,4")

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "content": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "url": "[String]",
            "dateCreate": "[long]",
            "lastModified": "[long]"
        },
        "dateCreated": "[long]",
        "lastModified": "[long]",
        "reqLinks": [
            "<ReqLink Array>"
        ]
    }
]
```

***

# 38. Update Request

Update a request

**URL** : `/requests/{id}`

**Method** : `PUT`

**URL Params** : `{id} = [integer]`

**Data Params** : 

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreate": "[long]",
        "lastModified": "[long]"
    },
    "dateCreated": "[long]",
    "lastModified": "[long]",
}
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
{
    "id": "[Integer]",
    "title": "[String]",
    "format": "[String]",
    "description": "[String]",
    "content": {
        "id": "[Integer]",
        "title": "[String]",
        "format": "[String]",
        "description": "[String]",
        "url": "[String]",
        "dateCreate": "[long]",
        "lastModified": "[long]"
    },
    "dateCreated": "[long]",
    "lastModified": "[long]"
}
```

***

# 39. Update Request Links

Update a set of ReqLinks that contain a given request.

**URL** : `/requests/{id}/req-links`

**Method** : `PUT`

**URL Params** : `{id} = [integer]`

**Data Params** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

## Success Response

**Code** : `200 OK`<br/>
**Content** : 

```json
[
    {
        "id": "[integer]",
        "request": {
            "id": "[Integer]",
            "title": "[String]",
            "format": "[String]",
            "description": "[String]",
            "content": {
                "id": "[Integer]",
                "title": "[String]",
                "format": "[String]",
                "description": "[String]",
                "url": "[String]",
                "dateCreate": "[long]",
                "lastModified": "[long]"
            },
            "dateCreated": "[long]",
            "lastModified": "[long]"
        },
        "module": {
            "id": "[integer]",
            "subject": "[String]",
            "created": "[long]",
            "parents": [
                "<Module Array>"
            ]
        }
    }
]
```

***

# 40. Delete Request

Delete a request

**URL** : `/requests/{id}`

**Method** : `DELETE`

**URL Params** : `{id} = [integer]`

**Data Params** : None

## Success Response

**Code** : `200 OK`<br/>
**Content** : None

***