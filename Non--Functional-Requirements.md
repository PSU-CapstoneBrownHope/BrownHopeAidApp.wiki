**Non-Functional Requirments** are requirements that specify criteria that can be used to judge the operation of a system, rather than specific behaviors. They are contrasted with functional requirements that define specific behavior or functions. [^1]

[^1]: https://en.wikipedia.org/wiki/Non-functional_requirement

## List of Non-Functional Requirements

**----All requirements are pending review----most information comes from previous term's requirements document----**

### Non-functional User Requirements
Many users do not have access to desktops or laptops, so it is important that the project be easy to access and use on any mobile device.

### Non-functional System Requirements
Since this software will contain and update private information including residential addresses, data and information privacy and security are crucial. In addition to prioritizing information security throughout the system, the development team should:
* Explore implementing two-factor authentication when creating a profile
* Meet PWA acceptance criteria, which include service over a secure (https) network
* Follow best practices for DDoS protection on GCP
* Confer with BRF intake team to ensure all known vulnerabilities are addressed
* Be aware of best practices when using AirTable’s APIs

Additionally Airtable’s RESTful API is rate-limited to 5 requests per second, but downstream responses for GETs max out at 100 records per response object, while upstream POST/PUT/PATCH are limited to 10 records per request object. These limitations should be sufficient for our purposes.

Project source code will be licensed under the MIT open source license.
