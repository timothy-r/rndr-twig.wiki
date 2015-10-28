# Front controller service

* Implement the same api for clients as each render service
* Remove the template extension from the requests
* Support a set of 1+ render services which each use a single engine to render templates
* Render services announce themselves to the front controller together with the type of template they support.
* On receiving a template file the front controller uses the content type of the request to select the render service to send the request on to, eg. use a content type like application/vnd.render.twig-v1+html 
* On rendering a template the front controller needs to discover the service to perform the render operation - store a set of all the existing template paths and the service that handle them?

