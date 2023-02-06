* Move to main page after a successful login and only then wait for data (accounts and tag).
* Create a façade for all fetching (over ky).
  * Handle 401 responses in one place.
  * Handle aborting all requests in progress.
* Handle other ky timeout errors (they do not have a response property).