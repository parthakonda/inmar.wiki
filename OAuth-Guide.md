## Create OAuth App
Under setup/OAuth you can create new application

## Get token
``POST `
 `{`
   `'client_id':'<your_client_id>',`
   `'client_secret':'<your_client_secret>',`
   `'grant_type':'client_credentials',`
   `'scope':'write'`
`}`` 
## Call API service
``GET`
 `/api/v1/location/`
 `headers: `
 `{`
    `'Authorization': 'Bearer <token>'`
 `}``
## OAuth API Usage

`
Get oauth_api.py
You need to have requests module installed
`pip install requests`

`from oauth_api import RESTApi`
`CONFIG = {`
   `'ORIGIN':'',`
   `'CLIENT_ID':'',`
   `'CLIENT_SECRET':''`
`} `
`api_ref = RESTApi(**CONFIG)`
`response = api_ref.list(resource="/api/v1/location/")`

### Available Methods

`.list()`
`.retrieve()`
`.create()`
`.update()`
`.destroy()`
