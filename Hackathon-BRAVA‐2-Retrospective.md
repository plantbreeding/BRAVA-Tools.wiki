Over the course of the hackathon we were able to integrate the `brapi-schema-tools` analyse package to test all of the endpoints for a server.

This helped to keep the amount of custom code required in BRAVA-Tools down to a minimum, and provided we can continue to add features to the schema tools we can keep implementing the brava-tools this way.

It should also be relatively easy to convert the repo into an all in one cli tool as well.

Some implementation ideas I had percolating while trying to get to the MVP were:

* The ability to see the validation request and response result tree.  One thing I didn't really like about the original BRAVA is that you can't see what was actually sent and returned.
* Add functionality to test specific endpoints or cores.  The all in one test can take quite a long time, and I think most BrApps don't actually need all endpoints functioning/compatible
* Add functionality to test all CRUD endpoints or only GET/search.  This seems like something we should consider because it's possible not all servers want to test the creation endpoints if the data will remain in their database.  This is something we also might not want to consider until DELETE endpoints exist for all BrAPI entities so at the end of all the creation/update tests we can delete the entries we created.

Some questions that arose during the implementation that I left unsolved:
* What should we for a validated endpoint when it passed all the tests?  I could not get all of the validated successful tests to return once testing was complete using brapi-schema-tools.  If we want it to look similar to the test/response messaging in the old IPK app we need to figure out how to get this feature in the schema tools operational, or developed if it doesn't exist.


Things that were left unimplemented for hackathon's sake:
* Token auth is still currently unimplemented.  Only servers without authorization will work for now.  This should be a pretty simple integration with the schema tools to support this.  The controller already receives the token input just didn't have time to finish it up.
* Running against only server-info urls for a server was not implemented.  I didn't see a lot of functionality in the schema-tools to run specific endpoints, so I decided to just run validation against all endpoints in the schema regardless if they are in the server-info.  If there's a way to test specific endpoints only in the schema-tools we could optimize this a bit.  If there isn't and we don't plan on implementing that, we can just drop all unmatched schema endpoints in the validation testing.
* Create a custom analysis-options.yamls specifically for BRAVA-Tools. This is something we should do if we want to enable testing endpoints other than GET and search endpoints.  Additionally, I believe this is how we can configure our tests for creation, but we might also want to see if there's a way to do that programmatically with the schema-tools.
* Search endpoint testing seems to fail because schema-tools sends empty request to server.  All search endpoint tests fail with 415 right now because the schema-tools is not sending a request body to the server, which it expects.  This is likely just a configuration problem with the schema-tools where we need to provide some test for the search endpoints, but not sure.
* Vendor/Vendor Order endpoints seem to be failing validation with the schema-tools.  All of the failures claim to be looking for a prerequisite they can't find: `/vendor`.  This seems like something that could be addressed via a configuration yaml, but for now the failing endpoints are ignored in the default analysis-options.yaml in the schema-tools.  Seems like we should fix this.
* There are several unmatched endpoints from the schema.  Not sure how to address this, I think it means this endpoints were not found in the server-info of the testing server in brapi?  What does brapi-schema-tools do in this case?  Are the endpoints simply not testing then? 
```
2026-05-19T10:55:16.214-04:00  WARN 75541 --- [nio-8080-exec-1] .b.s.a.BrAPISpecificationAnalyserFactory : Unmatched endpoint POST '/lists/{listDbId}/data'
2026-05-19T10:55:16.214-04:00  WARN 75541 --- [nio-8080-exec-1] .b.s.a.BrAPISpecificationAnalyserFactory : Unmatched endpoint POST '/lists/{listDbId}/items'
2026-05-19T10:55:16.740-04:00  WARN 75541 --- [nio-8080-exec-1] .b.s.a.BrAPISpecificationAnalyserFactory : Unmatched endpoint PUT '/images/{imageDbId}/imagecontent'
```

Lingering brapi-schema-tools questions:
* For the spec that is being used with schema-tools I am using the spec hosted on the brapi swagger page directly, and I'm not sure if instead I should be using the generated open-api schema that can be created using the shema-tools directly.  I think maybe eventually once it's up to snuff the generated schema should be the one hosted on the swagger site?
* I ended up editing the schema-tools repo directly to make some of the open api objects public to parse through them to map the url paths for the endpoints to their associated tags.  These tags are what are used on the swagger frontend and the old BRAVA to display things nicely, like Observation Units instead of entityName=Observationunit.  There didn't seem to be functionality inside of the schema tools to group tests/validations this way, so I kind of adhoc made it in BRAVA-Tools using the newly public open api objs.  I think this would be a great feature for the schema-tools and something we would want for the CLI, as looking at it based off entity-name seems a bit clunky and not display friendly.
* We need more documentation and examples of how to use the schema-tools and analysis library.  There are many configuration options and features which seem helpful but I"m not totally sure I'm using them correctly.  Documentation would help with this greatly.
