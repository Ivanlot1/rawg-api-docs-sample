# RAWG API documentation sample (unofficial)

Returns a list of video game platforms. Use it to get platform IDs for filtering games.

> This is an unofficial sample with data provided by RAWG.

## What's included

| Endpoint | Status |
|---|---|
| `GET /platforms` | Done |

## View the API reference

- Interactive: [SwaggerHub](https://app.swaggerhub.com/apis/none-1fb/API_for_portfolio/1.0.1) 
- Source: [`openapi.yaml`](openapi.yaml)

## Quick start

Every request needs your API key in the key query parameter. You can get the API key on the https://rawg.io/apidocs website.

To send your first request:
1. Open Terminal and paste the command shown below.
```bash
curl "https://api.rawg.io/api/platforms?key=YOUR_API_KEY&page_size=2"
```
2. Replace ``YOUR_API_KEY`` with your key.
3. Run the command.
You get a JSON response with the first two platforms. For all parameters and response fields, see the [API reference](openapi.yaml).

## How this was made

1. **Explored the API.** Sent requests to `GET /platforms` with Postman and studied the real responses.
2. **Documented every field.** Each field in the reference comes from an actual response I saw in Postman.
3. **Wrote the OpenAPI spec.** Described the endpoint in OpenAPI 3.0.3, validated it in SwaggerHub, and checked that the example matches the schema.

## Tools

OpenAPI 3.0.3, SwaggerHub, Postman.

## Author

Ivan Lotoshnikov. [LinkedIn](https://www.linkedin.com/in/ivan-lotoshnikov-6b2ba4179/)
