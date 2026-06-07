## 1. My Choice

I used CosmosDB for persistence with my function app.

## 2. Justification

Since I'm dealing with JSON data, it was the most natural fit. CosmosDB works well for Azure, and if we want lesser vendor lock-in, we can use it with the MongoDB API, since that will give us more flexibility to move to AWS, MongoDB or other databases that support it's API. Additionally, MongoDB uses BSON, its own document filetype, which is highly compatible with JSON.

## 3. Alternatives Considered

Blob storage was also considered, since it would have been an interesting choice for data persistence, but the lack of operations it provides and the heavy function-side handling would make it quite complex to implement as a solution, especially for production.

## 4. Cost Considerations

CosmosDB runs a compute-based model, so we don't need to worry about uptime equating to costs.