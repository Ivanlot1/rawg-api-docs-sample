# RAWG API documentation sample (unofficial)

A sample of API reference documentation for the RAWG Video Games Database API, created for a technical writing portfolio.

> This is an unofficial sample. It is not affiliated with RAWG. Data provided by [RAWG](https://rawg.io).

## What's included

| Endpoint | Status |
|---|---|
| `GET /platforms` | Done |
| `GET /games` | Planned |

## View the API reference

- Interactive: [SwaggerHub](https://app.swaggerhub.com/apis/none-1fb/API_for_portfolio/1.0.1)
- Source: [`openapi.yaml`](openapi.yaml)

## Quick start

Every request needs an API key in the `key` query parameter. Get a free key on the [RAWG API page](https://rawg.io/apidocs).

To send your first request:

1. Open Terminal and paste the command:

   ```bash
   curl "https://api.rawg.io/api/platforms?key=YOUR_API_KEY&page_size=2"
   ```

2. Replace `YOUR_API_KEY` with your key.
3. Run the command.

You get a JSON response with the first two platforms. For all parameters and response fields, see the [API reference](openapi.yaml).

## How this was made

1. **Explored the API.** Sent requests to `GET /platforms` with Postman and studied the real responses.
2. **Documented every field.** Each field in the reference is based on actual responses seen in Postman.
3. **Marked what is not verified yet.** Open questions, such as error responses and which fields can be null, are marked `TODO verify` instead of being guessed.
4. **Wrote the OpenAPI spec.** Described the endpoint in OpenAPI 3.0.3, validated it in SwaggerHub, and checked that the example matches the schema.

## Tools

OpenAPI 3.0.3, SwaggerHub, Postman, GitHub.

## Author

Ivan Lotoshnikov · [LinkedIn](https://www.linkedin.com/in/ivan-lotoshnikov-6b2ba4179/)
