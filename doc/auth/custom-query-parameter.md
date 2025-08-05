
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| access_key | `string` | You can get your API key by signing up at https://ipstack.com | `accessKey` |



**Note:** Auth credentials can be set using `customQueryAuthenticationCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'ipstack-api-wrapper';

const client = new Client({
  customQueryAuthenticationCredentials: {
    'access_key': 'access_key'
  },
});
```


