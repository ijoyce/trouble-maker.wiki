# Summary # 
This is an RFC to define the configuration format for scenarios.

# Motivation #
Allow for a configuration format that allows for simple and complex scenarios based on HTTP request path, query string and headers.

# Detailed Design #
**Examples**
* Inject failure 50% of the time for all requests to _/products/123_.
* Inject failure 100% of the time for all requests containing a cookie with the key of _X-Failure_ and a value of _true_.
* Inject failure 10% of the time for all requests containing a query string variable named _redirect_ with any value.
* Inject failure 100% of time for all requests to _/_ and containing a cookie with the key of _UserId_ and a value of _user1234567789_.

# Open Questions #
None at this time.