TESTS WIKI

# Why Docker?
This starter kit depends on multiple APIs to function correctly, requiring those APIs to be mocked out for the tests. Docker takes care of creating a Mountebank server for mocks, spinning up the starter kit then running the tests.

# Running tests
With Docker installed, use `docker-compose up --build` to run the tests. This will build all services and start them up. As this can be a lengthy process, you can build only the services you have changed:
- `docker-compose build scaffold-graph` for changes made to scaffold-graph.
- `docker-compose build tests` for changes made to tests.
- `docker-compose build mountebank` for changes made to the Mountebank server.

After running one of these commands, use `docker-compose up` to re-run the tests.

# Adding API mocks
As explained in the Why Docker? section, scaffold-graph depends on many APIs. Mountebank is used to create mock endpoints for testing to keep tests reliable. The following steps can be taken to add a mock:

## 1. Add mock data
The imposter must return mock data for scaffold-graph to consume. Mock data should match what the API the imposter is replacing returns. The mock data should be located in `test/utils/mocks`. This can then be imported and returned on imposter routes, described in the next step.

## 2. Add an imposter
An imposter is a definition for a mock API. Imposters are to be added to `test/utils/imposters`, usually following the pattern of one imposter file per connector. Multiple routes can be defined in the file. Below is an example of an imposter file:
```js
import articleMock from '../mocks/archive-article.json';

const article = {
  uri: 'archive/article/1234',
  verb: 'GET',
  res: {
    statusCode: 200,
    responseHeaders: {
      'Content-Type': 'application/json',
    },
    responseBody: JSON.stringify(articleMock),
  },
};

export default [article];
```

The `uri` field from the example above will resolve to `http://mountebank:5001/archive/article/1234` . Ensure that all route URIs inside of an imposter file are prefixed for uniqueness. In the example above, `archive/` should be prefixed to all route URIs in that file.

Mock data can be imported and returned through the `responseBody` field on the `res` object. Ensure that JSON data is `stringified`.1

## 3. Set environment variable
To make scaffold-graph talk to the Mountebank imposters rather than the real APIs, the `docker-compose.yml` file must specify the URL to replace. Ensure you've added an environment variable in `src/config/index.js` for the API your connector will use and that your connector consumes this variable.

```
services:
  scaffold-graph:
    environment:
      - PORT=5000
      - NODE_ENV=production
      - DISCOVERY_ARCHIVE_URL=http://mountebank:5001/archive
```

Add the environment variable name to the environment section of the scaffold-graph service in `docker-compose.yml`, with the value being `http://mountebank:5001/{YOUR_API_PREFIX}`. `{YOUR_API_PREFIX}` is the prefix you used in your imposter file.