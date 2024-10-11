Start with: https://github.com/opensourceBIM/BIM-Bot-services/wiki

This page describes what to do if you want to run services.

# 1. Get a list of service providers

This step is optional if you already known your service provider, or if you provide your own service provider.

For convenience, the opensourceBIM group keeps track of a list of known service providers. If you are a service provider, please contact us to add you to the list.

This list can be accessed on the following URL: https://github.com/opensourceBIM/BIMserver-Repository/blob/master/serviceproviders.json

The content looks like this:
```json
{
  "active": [
    {
      "name": "Default localdev BIMserver",
      "description": "Default localdev BIMserver",
      "listUrl": "http://localhost:8080/servicelist"
    }, {
      "name": "2nd localdev BIMserver",
      "description": "2nd localdev BIMserver",
      "listUrl": "http://localhost:8081/servicelist"
    }, {
      "name": "Default JAR runner",
      "description": "Default JAR runner",
      "listUrl": "http://localhost:8082/servicelist"
    }, {
      "name": "Experimentalserver.com",
      "description": "Experimental BIMserver",
      "listUrl": "https://thisisanexperimentalserver.com/servicelist"
    }
  ]
}
```

# 2. Get a list of services

The selected service provider provides a URL on which a list of services is made available. For example `https://thisisanexperimentalserver.com/servicelist`

This service list looks like this:
```json
{  
   "services":[  
      {  
         "id":3473462,
         "name":"Simple Analyses Service",
         "description":"BIMserver plugin that provides an analysis of a model and and outputs it into json",
         "provider":"Experimental Server",
         "providerIcon":"/img/bimserver.png",
         "inputs":[  
            "IFC_STEP_2X3TC1"
         ],
         "outputs":[  
            "UNSTRUCTURED_UTF8_TEXT_1_0"
         ],
         "oauth":{  
            "authorizationUrl":"https://thisisanexperimentalserver.com/oauth/authorize",
            "registerUrl":"https://thisisanexperimentalserver.com/oauth/register",
            "tokenUrl":"https://thisisanexperimentalserver.com/oauth/access"
         },
         "resourceUrl":"https://thisisanexperimentalserver.com/services"
      }
   ]
}
```

# 3. Start authentication

Authentication happens on a per-user basis. So you can't just store the login credentials of a service provider for all your users. The BIMbots protocol uses OAuth2 to delegate access rights.

## 3.1 Register application

This only has to be done once per `A`-`B` link. Remember that this has to be done again when for example `B` has been reset. A HTTP POST call has to be sent to the `registerUrl` URL.

Request
```json
{
  "redirect_url": "redirect url",
  "client_name": "name of this client",
  "client_description": "test",
  "client_icon":  "url to icon",
  "client_url": "url to client website",
  "type": "pull"
```

Example response (without the quotes)
```json
{
  "client_id": "client id",
  "client_secret": "clientSecret",
  "issued_at": "issued at",
  "expires_in": "expires in"
}
```

All the response values should be stored by system `A`. The meaning of those fields can be found in any OAuth2 documentation.

> When using BIMserver as a service provider (`B`), you can also do this step manually by using BIMvie.ws. Go to Server | OAuth Server and click "Manually register server".

## 3.2 Navigate to authorization URL

After the user or your application has selected the service from the service list [2](https://github.com/opensourceBIM/BIM-Bot-services/wiki/Building-a-client-application#2-get-a-list-of-services) and registered the application you can now redirect your user to the authorization URL of `B`. In most cases, `B` will require the user to login/register with a personal account. After login/registration the user will be presented with a screen where the user can decide whether to allow your application to act on your behalf. Some application will for example require this because running a service will cost you credits it will access private data.

> When running BIMserver as `B`, the screen the user will be presented with looks like this:
![](https://github.com/opensourceBIM/BIMserver/blob/master/Documentation/img/oauthbimviews.png)

The baseURL you'll be redirecting the user to (HTTP GET) can be found in the servicelist (`authorizationUrl`), for example `https://thisisanexperimentalserver.com/oauth/authorize`.

The arguments required for this redirect are:

| Field | Description |
| --- | --- |
| redirect_uri | URI of the page the user will be redirected to after successful/failed authorization. You can use the special value "SHOW_CODE" if your application is not webbased and you want the user to copy&paste the code to your application. |
| response_type | "code" |
| client_id | "client_id" (see [3.1](https://github.com/opensourceBIM/BIM-Bot-services/wiki/Building-a-client-application#31-register-application)) |
| auth_type | "service" // Because we want to run a service, other types exist |
| state | Stringified JSON in which additional state can be encoded. For running services this is a simple json object with one field called "_serviceName", the value should be the "name" found in [2](https://github.com/opensourceBIM/BIM-Bot-services/wiki/Building-a-client-application#2-get-a-list-of-services). |

Of course you should make sure that every single field is properly URL encoded.

## 3.3 Handling the redirect and storing the authorization

Whatever happens after the redirect is basically a black box for application `A`. The application comes back alive when the redirected URL gets called. You should make sure your application actually does detect this URL (pattern).

The fields available in the redirect are:

| Field | Description |
| --- | --- |
| code | The authorization code, this is what your application can now use to run services on `B` for this user, make sure you store it |
| address | Address for API calls on `B`, this is where stuff gets weird. We need this URL to be able to calls on BIMserver, but what does this address mean on non-BIMserver applications, I no have no idea. |
| soid | The Service Object Identifier, also very BIMserver specific. This is the unique ID of the selected user configuration for the specified service on BIMserver. |
| serviceaddress | URL to which the actual service input can be sent |

> In the oauth demo application, we use the "address" and "soid" to get additional information about the service (it's name basically) to show to the user. In theory both fields can be ignored/are not required.

# 3.4 Getting an access token
This step is currently not implemented, so you can just skip it, also refresh tokens are not implemented.

# 4. Calling the BIMbot

Now it's time to call our BIMbot. Calling BIMbots is done with a HTTP POST. The URL of the POST can be constructed by appending `serviceaddress` and `soid`, so I guess the `soid` is required after all. In future versions this will probably be just `serviceaddress` to make life easier.

Example post URL: `http://localhost:8080/services/3014734`

**HTTP Request Headers:**

| Header | Optional | Value | Example |
| --- | --- | --- | --- |
| Input-Type | No | The [Input-Type](https://github.com/opensourceBIM/BIM-Bot-services/wiki/Schemas) | IFC_STEP_2X3TC1 |
| Context-Id | Yes | A Context-Id, you can only provide this when this is the second time running this service. By sending it you indicate that this model you are sending belongs to the same context (project for example). Some servers might be able to do something with it (e.a. store all models together in the same project). |
| Token | No | The token, this is the "code" from step 3.3 | |
| Accept-Flow | No | A list of flow-types this client accepts. The preferred flow should come first. Depending on the capabilities of `B` and the information sent as Accept-Flow a specific flow will be used. Current types: "SYNC": "ASYNC_WS" | ASYNC_WS, SYNC |

**HTTP Request Body (example):**
```
ISO-10303-21;
HEADER;
FILE_DESCRIPTION(('ArchiCAD 11.00 Release 1 generated IFC file.','Build Number of the Ifc 2x3 interface: 63090 (13-06-2008)\X\0A'),'2;1');
FILE_NAME('S:\\[IFC]\\COMPLETE-BUILDINGS\\FZK-MODELS\\Buerogebaeude-Zones\\ArchiCAD-11\\Institute-Var-2\\IFC2x3\\AC11-Institute-Var-2-IFC.ifc','2008-07-03T15:22:43',('Architect'),('Building Designer Office'),'PreProc - EDM 4.5.0033','Windows System','The authorising person');
FILE_SCHEMA(('IFC2X3'));
ENDSEC;

DATA;
#1= IFCORGANIZATION('GS','Graphisoft','Graphisoft',$,$);
#5= IFCAPPLICATION(#1,'11.0','ArchiCAD 11.0','ArchiCAD');
#6= IFCPOSTALADDRESS(.HOME.,'Home Address','private','Germany',$,'3640','Karlsruhe','Baden-Wuerttemberg','76021','Germany');
#9= IFCPOSTALADDRESS(.OFFICE.,'Office Telecom Address','official','Building 445',$,$,'Eggenstein-Leopoldshafen ','B.-W.','76344','Germany');
...
ENDSEC;

END-ISO-10303-21;
```
**HTTP Response Headers**

| Header | Value | Example |
| --- | --- | --- |
| Output-Type | [Output type](https://github.com/opensourceBIM/BIM-Bot-services/wiki/Schemas) | UNSTRUCTURED_UTF8_TEXT_1_0 |
| Data-Title | The title of the output, given by the service | BimBotDemoService Results |
| Content-Type | Content-Type | text/plain;charset=utf-8 |
| Content-Length | Content-Length | 72 |
| Context-Id | Some servers create a context when a service is being run, in those cases a Context-Id is returned. A client can decide to store this Context-Id and send it as an HTTP whenever the service is being run on the same project for example. | |

**HTTP Response Body (example)**
```
Output Data:
Number of objects: 1759
Number of products: 54
Number of triangles: 912
```