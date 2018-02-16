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

The selected service provider provides a URL on which a list of services is made available. For example https://thisisanexperimentalserver.com/servicelist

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