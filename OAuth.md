# 1. Register application

Oauth requires to register applications first. `A` will send an OAuth registration request to the registration endpoint of `B` (this is the "registerUrl" field of the JSON configuration). When implementing `A`, it can be useful to try and use an OAuth library. The registration JSON looks like this:

```json
{
  "type": "no idea what it's for",
  "client_name": "Name of the client",
  "client_url": "URL of client",
  "client_description": "Description of client",
  "client_icon": "",
  "redirect_url": ""
}
```

The response should look something like this:
```json
{
  client_id: 
  client_secret:
  issued_at:
  expires_in:
}
```

`B` will come up with a client_id (usually based on client_name) and client_secret. This is basically a shared secret. `B` should store this information. `A` should store this information as well because it is used in further communication.

The above process is only needed once per server-server link.

# 2. Authorization

This happens when a user of `A` adds a service. `A` will create a forward URL based on the "authorizationUrl" and client_id/secret generated in the previous step. The browser is then forwarded to this URL. `B` will have to handle this request. Depending on factors like available cookies/session and other settings, `B` can show multiple pages to the user asking for login credentials and/or the user's consent to allow `A` to send data to `B`. The last step in this process is to redirect the user back to `A`.

In this case no JSON is used, but URL parameters are.

Fields in the URL:
client_id, response_type, state. `B` can use the client_id to match with the database.

In the final URL to which the user is forwarded, B should include a "code". A will use this code combined with the client_secret to get a token from `B`.

# 3. Getting a token
`A` will send a JSON to `B`:
```json
{
  grant_type:
  code:
  client_id,
  client_secret
}
```

`B` responds with:
```json
{
  access_token: access_token
}
```

`A` should store this access_token. The authentication is now successfull and `A` will be allowed to authenticate on `B` on the user's behalve.
