This is a document relating to the various API routes that currently exist.

<details>

<summary>Product API Routes</summary>

# Product:

### Get:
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

### GetAll:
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

### Create:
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

### Delete:
Request: DELETE `https://localhost:7101/api/Product/13453b49-1e14-4e00-1131-08dcf762d41e`
<br/>
204 Response.
</details>