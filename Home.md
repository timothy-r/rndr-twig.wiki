This service uses twig templates. 

To support other templating libraries, eg. smarty or jade, we'd need to have a front controller service which implements the current API and forwards on requests to other services specific to the file being requested, based on extension? eg. *.twig -> render-twig, *.jade -> render-jade. The request accept header is used to indicate the format of the response, not how to generate that response body so I don't think it should be used to indicate the templating language.

This would allow php apps to use jade templates, and node apps to use smarty. 