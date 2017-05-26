
* [Uploading new resource](#uploading-new-resource)
* [Using uploaded resource](#using-uploaded-resource)
----

# Uploading new resource

`POST /api/v1/resources`

## Header params
| Key | Required | Type | Description |
|---|---|---|---|
| Hc-Token | yes | string(255) | Token provided by [interactivesolutions/honeycomb-apps](/interactivesolutions/honeycomb-apps) package |

## Data params
| Key | Required | Type | Example | Description |
|---|---|---|---|---|
| file| yes | file | [file_content] | A file you want to upload |

### Examples

**Request**

	POST /api/v1/resources

**Headers**

	Hc-Token:		3pIUfVeqsZnJhZCPBoBnlJHoc0Ued...

**Data**

	file:		FILE_DATA

**Response good**

	Status Code:		200 OK

```json
{
	"id": "633ae62b-ef4b-4483-99e9-4ec9a4fcb966",
	url": "http//domain/resources/633ae62b-ef4b-4483-99e9-4ec9a4fcb966" }
}
```

**Response bad**

	Status Code:		400 Bad Request

```json
{
	"success": false,
	"id": "ERROR ID",
	"message": "ERROR MESSAGE"
}
```

# Using uploaded resource
