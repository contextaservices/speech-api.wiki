## Authentication and Authorization

To be able to make requests to the Contexta Speech API, a client must provide the appropriate credentials. API endpoints expect to find security credentials included with every request in the Authorization header.

The Authorization header should have the following syntax:

`Authorization: <scheme> <credentials>`

Requests missing the Authorization header will return error response with status 403.

Currently the only supported authorization scheme is Basic. However, that is expected to change in the future.

### 1. Basic Scheme

To make a request to the contexta API using the Basic authentication scheme, you will need to have a Contexta generated API key. This key is confidential and should be treated as such. Any party with access to your API key, can make requests to the Contexta API on your behalf. Never submit your key over plain http. All requests to the Contexta API, done over http, will result in an error response with status 403.

If your API key is compromised, please contact us immediately to revoke your current key and be issued a new one.

Example:

`Authorization: Basic 12345`

### 2. JWT Scheme

To make a request to the Contexta Speech API using the JWT authentication scheme, you will need to register as a client first. The endpoint */clients/register* can be used to register as a client by providing a name, password and an email. Once a client is registered the */clients/login* endpoint can be used to get an access token to be provided in the authorization header. Tokens expire in 24 hours.

Example:
`Authorization: JWT <token>`
