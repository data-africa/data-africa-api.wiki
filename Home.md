The Data Africa API allows users to access slices of data across various sources from IFPRI. Data is available in both JSON and CSV formats.

## Endpoints
There are 3 different endpoints for the API, each one fulfilling a different role of extracting data from the site:

1. [Data](Data API) - retrieves variables from the most suitable database table (the "logic layer"), based on user-defined filters.

2. [Attributes](Attribute API) - matches the entity IDs returned in the [Data API](Data API) to some base attributes, such as their name and profile image.

3. [Search](Search API) - returns a list of fuzzy-matched results, based on a string query and optional filters.
