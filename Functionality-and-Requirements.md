# Overview
The current [IPK Validator](https://github.com/plantbreeding/IPK-BrAPI-Validator) contains a wide variety of features that clutters up the UI and makes it difficult to maintain.  It also utilizes older ThymeLeaf UI elements that are difficult to modify or modernize.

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

# Brainstorm
## BRAVA and Schema Tools Functionality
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

