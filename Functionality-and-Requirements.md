# Overview
The current [IPK Validator](https://github.com/plantbreeding/IPK-BrAPI-Validator) contains a wide variety of features that clutters up the UI and makes it difficult to maintain.  It also utilizes older ThymeLeaf UI elements that are difficult to modify or modernize. An attempt was made to update the code base, which included a new ThymeLeaf interface, Angular front end and Command line interface (CLI).

The BRAVA-Tools API is being created as a way to simplify what is actually required for a basic, simple validation process.

# Original Loose Requirements
Incorporate [brava-core](https://github.com/plantbreeding/IPK-BrAPI-Validator/tree/BRAVA-2-main/brava-app/core) from the IPK-Validator refactor branch, the [use-caseinator](https://github.com/plantbreeding/use-caseinator) BrApp Use Case Checker, and the logic from the analyse tool from [BrAPI-schema-tools](https://github.com/plantbreeding/brapi-schema-tools/tree/main/java/analyse) into one API (or CLI) that can be used to validate BrAPI-compatible servers and their endpoints.

Use this new API to create a new, modern web app that can be used easily to validate BrAPI-compatible servers.

This web app should have the following features:
* Validate servers given an endpoint, version, and authentication, if provided
* Determine if use cases for BrApps have the required endpoints implemented (and validated?) for a given server
* Create new use cases for BrApps and test them, provide a pipeline to facilitate adding these use cases to the use-caseinator library
* Have an easy way to switch between these different features, think tools in a tool belt

We've gotten decently far with these loose requirements, but at this point it is time to brainstorm and spec out the features and functionality we expect from both the API and the web app.

# Proposed Functionality 

The new version of BRAVA should be modular allowing users to integrate only the part of the code base required for their use case. The modules would be:

**Core** - A Java library that will send RESTful requests to a server and check for compliance to the BrAPI Specification. 
**Validator** - A Java library that will test all the Endpoints defined in a BrAPI Specification a given server.
**Use Case Checker (Use-caseinator)** - A Java library that will test will test only those Endpoint on a given server that are required for a specific Use Case.
**Web application** - A spring web-application that provide endpoints to call the Validator and Use-caseinator
**CLI** - A command line application (CLI) that calls the Validator and Use-caseinator

## Core

The Core API will consist of a Validator class that will send an HTTP Request to a specific endpoint and validate the Response. 

### Validator 

The validator will take in it's construction the following:
* The root BrAPI server URL - Mandatory
* An options POJO - Optional, default Options object would be created
* An AuthorizationProvider - No Authorization by default

The validator 'validate' method would take as an input the following
* The endpoint, that will be suffixed to the root URL - Mandatory. This will include any path parameters
* The HTTP method - GET, POST, PUT or DELETE - Mandatory
* An request object - Optional - The input will be treated differently depending on the HTTP method
* * GET - The expected request object would be a JSON object, Map or POJO

### HTTP Client

The standard [HTTP Client](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html) that is available from Java 11 is sufficient for the task, there is no need to use a 3rd party client

### Authentication and Authorization

Some BrAPI servers require Authorization though the use of a HTTP Header. AuthorizationProvider will be used by Validator class, which will provide the Authorization on request. Some Authentication methods require a token that can expire during the long process of validating many endpoints. For this reason the AuthorizationProvider will provide the Authorization header just in time and handle any requests to Authentication servers, SSO, refreshing of tokens etc. The Core API will provide the AuthorizationProvider implementations, although a developer may wish to provide their own implementations
* No Authorization - No header will be provider for cases when the server is not secured 
* Basic Authorization - A username and password is encoded and provided in the header
* Bearer Authorization - A Bearer token is provided in the header
* * The Provider can obtain the token directly from the calling code or via OAuth2 call to OAuth2 server, that will also handle requesting, refreshing, caching of the token in a local secured directory using a username and password, or client id and secret. 

### Technical Specification

The Core API will make use of 
* Java 21 or 25 which are both LTS
* Gradle 8.4 Java 21 or 9.1.0 if Java 25 is used
* Lombok for creating POJOs and builder classes
* Logging using SLF4J, allowing users to provide their own logging implementation. 
* Jackson JSON Library
* JSON comparison library - TBD
* JSON Schema library - TBD
* JSON Schema Validation library - TBD






### What do we find valuable and necessary to use from brava-core?
#### Response structure
The look of the response structure is pretty easy to structure on any frontend framework, grouping the calls within a BrAPI entity type, then looking at the results of each test from each call.
### What do we find valuable and necessary to use from schema-analyse
Utilizing another library to test data on an already defined schema instead of explicitly created tests like those defined in brava-core.  Is what is in schema-analyse enough in this regard?  What could we build on?

## Use Case Checker Functionality
### Should Use Case Checking in the API only validate that serverinfo endpoints are implemented for the use case, or should we also implement full BRAVA validation for those endpoints as well?  Should that idea be a two step process or all in one?
### What should the responses for the Use Case Checking look like? (Kinda depends on answers from above)

## CLI
Does this project need a CLI encapsulating all of these features that way?  Should probably be secondary to completing the web-app.

## Plans with old IPK Validator Repo
Do we retire it? Turn some of the other features into other APIs that can be used for tools, like reporting?

# Agreed Upon Requirements

