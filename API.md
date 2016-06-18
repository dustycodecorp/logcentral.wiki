# API
The API currently support the following methods. Please do have in mind that all requests made to the API must have a valid api_token in the url:

Example endpoint URL: **``http://logcentral.dev/api/logs/store?api_key=qwertyASD``**

Please note that all request must be POST and with a valid JSON body in order to be processed correctly, the response given by LogCentral will be a JSON response with a HTTP 200 code, that will look like this. 

 ```json
{
	"success": true,
	"message": "Log saved successfully"

}
```

Where: 

|  Field  |                     Value                     |
|:-------:|:---------------------------------------------:|
| success |                    Boolean                    |
| message | String, give some insight about what was made |

## Logs
``URL: api/logs``

The following actions are valid for: 

**Store ``/store``**
This method will allow you to save logs into the database, by using this request schema:
```json
{
	"action": "User log in",
	"date": "2016-06-10 11:05:00",
	"have_diff": false

}
```

If you choose to send a log with **``have_diff: true``** then you can add the diffs like this: 

```json
{
	"action": "User log in",
	"date": "2016-06-10 11:05:00",
	"have_diff": true,
	"diffs": [{
		"field": "name",
		"old_value": "Jhon doe",
		"new_value": "Jon snow"
	}, {
		"field": "direction",
		"old_value": "North",
		"new_value": "West?"
	}]

}
```