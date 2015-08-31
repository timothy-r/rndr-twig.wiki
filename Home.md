This service uses twig templates. 

To support other templating libraries, eg. smarty or jade, we could use a front controller service which implements the current API and forwards on requests to other services specific to the file being requested, based on extension? eg. *.twig -> render-twig, *.jade -> render-jade. 

_The request accept header is used to indicate the format of the response, not how to generate that response body so should not be used to indicate the templating language._

The front controller pattern would allow php apps to use jade templates, and node apps to use smarty, should they wish. 

The gain would be to separate application from the choice of templating engine and isolate it from changes going forward. UX developers would be free to pick from supported templating engines and developers could support any that the service offered. Migration from one engine to another would be enabled by simply writing new template files.

In fact this could hide the actual engine and route requests based on the file path/name alone.