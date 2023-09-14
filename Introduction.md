# Introduction

The REST API allows you to add new replays. Authentication to the API is achieved through the use of two distinct keys:
1. Tenant Key
* The Tenant Key is assigned directly to the user and remains constant, unable to be modified.
* This key serves as a unique identifier for the user account.
2. API Key
* The API Key can be generated through the following process: [[here]](https://replay.thehax.pl/apiKeys)
* It is primarily used for the purpose of signing and grouping replays.
* The name provided during the creation of this key will be associated with each replay submitted using it.

# Add new replay

### Rules:

1. The maximum size of a single replay is 5 MB.
2. One active API allows 100 replays to be uploaded in 24 hours. This means that if we send one replay every 15 minutes, we can record the room all the time.
3. Replays sent via API will not be displayed in the "Last replays" tab and in the user's replays. They will have a special link that is visible when editing the keys.

**Warning!** If you do not enter the API-Key in the header you will be treated as a "guest". The limit of replays entered per day will be much smaller.

### Example of sending a replay from HaxBall Headless using XMLHttpRequest:
```javascript
const http = new XMLHttpRequest();
http.onload = () => {
	const result = JSON.parse(http.responseText);
	if (result.success) {
		room.sendAnnouncement('New replay was uploaded: ' + result.url);
	}
}

http.open('POST', 'https://replay.thehax.pl/api/upload', true);

http.setRequestHeader('API-Key', 'ukt_b07ecf9091b3a3b284db7a41d8c7607b'); // Enter API Key
http.setRequestHeader('API-Tenant', 'ut_f98710e53b403efeea7390c791a6b637'); // Enter Tenant Key

const formData = new FormData();

formData.append('replay[name]', 'My new replay! ' + (new Date()).toISOString()); // ?string (optional)
formData.append('replay[private]', false); // boolean (required)
formData.append('replay[fileContent]', room.stopRecording()); // Uint8Array[] (required)

http.send(formData);
```

### Example of sending a replay from HaxBall Headless using fetch:
```javascript
const formData = new FormData();

formData.append('replay[name]', 'My new replay! ' + (new Date()).toISOString()); // ?string (optional)
formData.append('replay[private]', false); // boolean (required)
formData.append('replay[fileContent]', room.stopRecording()); // Uint8Array[] (required)

fetch("https://replay.thehax.pl/api/upload", {
	"headers": {
		"API-Key": "ukt_b07ecf9091b3a3b284db7a41d8c7607b", // Enter API Key
		"API-Tenant": "ut_f98710e53b403efeea7390c791a6b637" // Enter Tenant Key
	},
	"method": "POST",
	"body": formData
});
```

### Example of upload replay from existing file:

You need to set the response type to arraybuffer. This is necessary to correctly send the replay to the server.

```javascript
// Using fetch:
function getFileContent(url) {
	return new Promise((resolve, reject) => {
		fetch(url).then((file) => {
			file.arrayBuffer().then((fileContent) => {
				resolve(fileContent);
			}).catch((error) => {
				reject(error);
			});
		}).catch((error) => {
			reject(error);
		});
	});
}

// Using XMLHttpRequest:
function getFileContent(url) {
	return new Promise((resolve, reject) => {
		let http = new XMLHttpRequest();
		http.open('GET', url, true);
		http.responseType = 'arraybuffer';
		http.onload = () => {
			if (http.status >= 200 && http.status < 300) {
				if (http.response == null) {
					reject('content is null');
				} else {
					resolve(http.response);
				}
			} else {
				reject('status: ' + http.status);
			}
		}
		http.onerror = function(error) {
			reject(error);
		}

		http.send(null);
	});
}

getFileContent('https://replay.thehax.pl/5c6183fb-933b-4ae0-b53c-324626e0ca39/download').then((fileContent) => {
	const formData = new FormData();

	formData.append('replay[name]', 'My new replay! ' + (new Date()).toISOString()); // ?string (optional)
	formData.append('replay[private]', false); // boolean (required)
	formData.append('replay[fileContent]', new Uint8Array(fileContent)); // Uint8Array[] (required)

	// ... rest of code ...
});
```

### Example of a successful response:

```json
{
	"success": true,
	"code": 201,
	"url": "https://replay.thehax.pl/5c6183fb-933b-4ae0-b53c-324626e0ca39"
}
```

### Example of unauthorized:

```json
{
	"success": false,
	"code": 401,
	"message": "No token could be found."
}
```

This error occurs if the keys do not exist or are misspelled.

### Example of an incorrect response:

```json
{
	"success": false,
	"code": 422,
	"message": "The form is invalid.",
	"errors": [
		{
			"field": "fileContent",
			"message": "Your API has a limit of 100 replays per day."
		}
	]
}
```

Responses with the number 422 (Unprocessable entity), we get a list of errors in the "errors" path. Here are the possible cases:
* You have exceeded the file size.
* You have exceeded the number of replays added to the API in 24 hours.
* You sent an empty replay.
* You have uploaded an invalid file.

... and others not described above.

### Example of server error response:

```json
{
	"success": false,
	"code": 500,
	"message": "An error occurred while uploading the file to the server. Please try again later."
}
```

A server error can occur if you have run out of disk space or there is another error on our side. You should then report it to us.

# URL Creator

Each replay supports an additional two functions that you can support on the API side.
They add to the URL of the replay:
1. `t={?int}` by passing the number of seconds, you can indicate to the user from when to watch a particular replay. The default is 0.
2. `start={?boolean}` by specifying start to false by default the replay will be stopped. The default is true.

Example: https://replay.thehax.pl/d39a7b92b7c11d293736684bd6734c1f?t=1452&start=false

The replay in this case will start at 24 minutes and 12 seconds and is stopped.