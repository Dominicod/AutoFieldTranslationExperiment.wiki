This is a document relating to the various API routes that currently exist.

<details>

<summary>Web API Routes</summary>

# Get Health:
Request: GET `https://localhost:7101/api/health`
<br/>
200 Response:
```
OK
```

</details>

<details>

<summary>Product API Routes</summary>

# Get Product:
Request: GET `https://localhost:7101/api/Product/13453b49-1e14-4e00-1131-08dcf762d41e`
<br/>
200 Response:
```
{
  "id": "13453b49-1e14-4e00-1131-08dcf762d41e",
  "name": "Hello World!",
  "translations": {
    "names": [
      {
        "id": "3fbc8ee5-e16e-4028-d48f-08dcf762d41f",
        "languageCode": "en-US",
        "key": "Name",
        "value": "Hello World!"
      },
      {
        "id": "3f02b0f7-7683-4ca0-d490-08dcf762d41f",
        "languageCode": "es-MX",
        "key": "Name",
        "value": "¡Hola mundo!"
      },
      {
        "id": "4248d03f-8b6e-4b48-d491-08dcf762d41f",
        "languageCode": "de",
        "key": "Name",
        "value": "Hallo Welt!"
      }
    ]
  }
}
```

# GetAll Products:
Request: GET `https://localhost:7101/api/Product`
<br/>
200 Response:
```
[
  {
    "id": "13453b49-1e14-4e00-1131-08dcf762d41e",
    "name": "Hello World!",
    "translations": {
      "names": [
        {
          "id": "3fbc8ee5-e16e-4028-d48f-08dcf762d41f",
          "languageCode": "en-US",
          "key": "Name",
          "value": "Hello World!"
        },
        {
          "id": "3f02b0f7-7683-4ca0-d490-08dcf762d41f",
          "languageCode": "es-MX",
          "key": "Name",
          "value": "¡Hola mundo!"
        },
        {
          "id": "4248d03f-8b6e-4b48-d491-08dcf762d41f",
          "languageCode": "de",
          "key": "Name",
          "value": "Hallo Welt!"
        }
      ]
    }
  }
]
```

# Create Product:
Request: POST `https://localhost:7101/api/Product`
```
{
  "name": "Hello World!"
}
```
<br/>
201 Response:

```
{
  "id": "13453b49-1e14-4e00-1131-08dcf762d41e",
  "name": "Hello World!",
  "translations": {
    "names": [
      {
        "id": "3fbc8ee5-e16e-4028-d48f-08dcf762d41f",
        "languageCode": "en-US",
        "key": "Name",
        "value": "Hello World!"
      },
      {
        "id": "3f02b0f7-7683-4ca0-d490-08dcf762d41f",
        "languageCode": "es-MX",
        "key": "Name",
        "value": "¡Hola mundo!"
      },
      {
        "id": "4248d03f-8b6e-4b48-d491-08dcf762d41f",
        "languageCode": "de",
        "key": "Name",
        "value": "Hallo Welt!"
      }
    ]
  }
}
```

# Update Product:
Request: PUT `https://localhost:7101/api/Product`
```
{
  "id": "ba9278ee-90c3-47a7-8931-08dcf766a206",
  "name": "Hello World - Changed"
}
```
<br/>
204 Response.

# Delete Product:
Request: DELETE `https://localhost:7101/api/Product/13453b49-1e14-4e00-1131-08dcf762d41e`
<br/>
204 Response.
</details>

<details>

<summary>Language API Routes</summary>

# GetAll Languages:
Request: GET `https://localhost:7101/api/Language`
<br/>
200 Response:
```
[
  {
    "code": "es-MX",
    "isDefault": false,
    "translations": [],
    "id": "42fa4285-8a91-43c9-cec3-08dcf762c4b5"
  },
  {
    "code": "de",
    "isDefault": false,
    "translations": [],
    "id": "97561937-8de9-4ed8-cec4-08dcf762c4b5"
  },
  {
    "code": "en-US",
    "isDefault": true,
    "translations": [],
    "id": "1bc7d4f7-436f-4794-b264-bb1663ca6671"
  }
]
```

# Create Language:
Request: POST `https://localhost:7101/api/Language`
```
{
  "code": "de"
}
```
<br/>
201 Response:

```
{
  "id": "97561937-8de9-4ed8-cec4-08dcf762c4b5",
  "code": "de",
  "isDefault": false
}
```

# SetDefault Language:
Request: PUT `https://localhost:7101/api/Language/SetDefault/1bc7d4f7-436f-4794-b264-bb1663ca6671`
<br/>
204 Response.

# Delete Language:
Request: DELETE `https://localhost:7101/api/Language/13453b49-1e14-4e00-1131-08dcf762d41e`
<br/>
204 Response.
</details>