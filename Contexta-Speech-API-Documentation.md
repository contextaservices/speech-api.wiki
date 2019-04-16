

# Introduction

Welcome to the Contexta Speech API. This API offers you a powerful service that can be used to translate audio into text. Our API is REST-based to match the latest standard of API design. Currently we only support Dutch and English, more languages will follow soon.

Our service is asynchronous which means you upload the audio in one API call and get a transcriptionId in return while the transcription process is running on the server. By checking the status with the **/transcripts/status** service you can find out when the transcription is done and download it with the **transcripts** service.

# Clients

**URL:**

```/clients```

**Description:**

Client related endpoints

## 1. Register

**URL:**

```/clients/register```

**Description:**

Register as a new client

**Method:**

```POST```

**Request Body:**

```javascript
{
"name":String,
"email":String,
"password":String,
"referral":String <existing client Id>
}
```

**Success Response:**
```javascript
{

"data": {
 "token": String,
 "auth": true/false
}
}
```

**Error Response:**

* Status 400: Missing required field from request body or password does not follow the requirements.

Password must be at least 8 characters with one uppercase, one lowercase and one number

* Status 500: Unknown server error.



## 2. Login

**URL:**

```/clients/login```

**Description:**

Register as a new client

**Method:**

```POST```

**Request Body:**

```javascript
{
"email":String,
"password":String
}
```

**Success Response:**
```javascript
{

"data": {
 "token": String,
 "auth": String
}
}
```

**Error Response:**

* Status 400: Missing required field from request body or password does not follow the requirements.

Password must be at least 8 characters with one uppercase, one lowercase and one number

* Status 403: Wrong email/password given

* Status 500: Unknown server error.

## 4. Me

**URL:**

```/clients/me```



**Description:**

Retrieve information about the logged in client

**Method:**

```GET```

**Request Headers:**

**Request Body:**
Empty

**Success Response:**
```javascript
{

"data": {
  "name": <String name of the client>,
  "persistData": <Boolean showing if the client audio data is persisted.>
  "remainingCreditInSeconds":<Number of audio seconds that the client can still upload.>
  }
}
```

**Error Response:**

* Status 400: Audio field is empty.

* Status 412: Upload file has size 0.

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].

* Status 500: Unknown server error.


# Decoders

**URL:**

```/decoders/```

**Description:**

Access Contexta available decoders.

**Request Body:**

```javascript
{

}
```

**Success Response:**
```javascript
{

"data": 
 {
  "id": <String>,
  "name": <String>,
  "persistData": boolean,
  }
}
```

**Error Response:**

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].

* Status 500: Unknown server error.




## 1. List

**URL:**

```/decoders/```

**Description:**

Get a list of available decoders with a title and a simple description to choose from.

**Method:**

```GET```

**Request Body:**

```javascript
{

}
```



**Success Response:**
```javascript
{

"data": 
 decoders: [
  "title": <String>,
  "description": <String>,
  "_id": <String>,
  "lang": <String ISO code>,
  ]
}
```

**Error Response:**

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].

* Status 500: Unknown server error.


# Transcripts

**URL:**

```/transcripts/```

**Description:**

Manage and view audio transcriptions.

## 1. Create

**URL:**

```/transcripts/create```



**Description:**

Upload new audio file to be transcribed. The file must honor the following conditions:

* File format is __.wav__, __.mp3__ or __.opus__ . Uncompressed formats are always preferred.

* Encoding: pcm_s16le

* Bitrate is at least 32k and sampling rate at least 8khz

* For optimal performance of the speech recognition engine, we recommend a bitrate of 256k and sampling rate of 16khz


**Method:**

```POST```

**Request Headers:**

```
Content-Type: multipart/form-data
```

**Request Body:**

```javascript
{
"audio": <uploaded file>
"audioLink": <A URL to a publicly hosted audio file. This is an alternative to the 'audio' field. The system will download the audio from this URL directly>
"data": <a json object which is passed through as is to the callback url (if given) when transcript is done.>
"callbackurl": <a post endpoint where a notification is sent when transcription is done.>
"progressNotifications": < a post endpoint where a notification is sent when transcription progress changes.>
"decoder": <String id of one of the decoders retreived by GET /decoders. If missing, standard Dutch decoder is used>
"numSpeakers": <number of speakers in the audio file (default 2)>
}
```
**Callback URL**

Requests to the create endpoint can provide an optional request body field `callbackurl` with a URL. Once the transcript is done, the callback url will receive a post request with body:
```javascript
{
"transcriptUrl": <a url at which the transcript xml can be retrieved.>
"status": <DONE | FAILED>
"data": <metadata object that was sent with the create request, returned as is>
}
```

**audioLink**

This field can be used to provide the remote location of a publicaly hosted audio file. This field can be used as an alternative to the audio field. This allows files larger than the upload limit to be transcribed. If both the audio and audioLink field are present, the audio field is used and the audioLink field is ignored.

**progressNotifications**

Requests to the create endpoint can provide an optional request body field `progressNotifications` with a URL. When progress of the decoding process changes, the callback url will receive a post request with body:
```javascript
{
"progress": <percentage of progress of the decoding process done.>
"data": <metadata object that was sent with the create request, returned as is> 
"message": <String with the format: "request progress report 90%">
}
```
**Success Response:**
```javascript
{

"data": {
  "transciptId": <String id>
  }
}
```

**Error Response:**

* Status 400: Audio field is empty.

* Status 412: Upload file has size 0.

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].

* Status 500: Unknown server error.

## 2. Status

**URL:**

```/transcripts/status/:transcript_id```

**Description:**

Check the status of the transcription process for a previously uploaded file

**Method:**

```GET```


**Success Response:**
```javascript
{

"data": {
  "transciptId": <String id>,
  "status": <one of (PROCESSING, DONE, FAILED)>
  }
}
```

**Error Response:**

* Status 404: Transcript with id <transcript_id> belonging to this client was not found.

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].

* Status 500: Unknown server error.

## 3. Get

**URL:**

```/transcripts/:transcript_id```

**Description:**

Client is redirected to location of a json file with the transcript of a previously uploaded audio.

**Method:**

```GET```


**Success Response (302):**

Response body is empty.

A redirect to the location of the transcript file with json format.

**Error Response:**

* Status 404: Transcript with id <transcript_id> belonging to this client was not found.

* Status 412: Transcript does not have status "ready" yet.

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].


* Status 500: Unknown server error.

## 4. Show (legacy)

**URL:**

```/transcripts/show/:transcript_id```

**Description:**

Client is redirected to location of a xml file with the transcript of a previously uploaded audio.

**Method:**

```GET```


**Success Response:**

Response body is empty.

A redirect to the location of the transcript file with xml format.

**Error Response:**

* Status 404: Transcript with id <transcript_id> belonging to this client was not found.

* Status 412: Transcript does not have status "ready" yet.

* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].


* Status 500: Unknown server error.

## 5. List

**URL:**

```/transcripts```

**Description:**

List uploaded transcripts

**Method:**

```GET```

*Query Params*

```javascript
limit=<number of results to return>
skip=<number of results to skip (for paging)
```



**Success Response (200):**

Response body is a list of transcript objects.

**Error Response:**



* Status 401: API key not authorized to access this resource.

* Status 403: 

    * Authorization header is missing.
    * Authorization header has incorrect format. see [[Authentication and Authorization|Authentication and Authorization]].


* Status 500: Unknown server error.