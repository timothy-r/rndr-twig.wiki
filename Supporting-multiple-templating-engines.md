# Front controller service

* Implement the same api as the render service
* Support a set of 1+ render services which each use a single engine to render templates
* _Render services announce themselves to the front controller together with the type of template they support. _
* On receiving a template file the front controller service uses the content type of the request to select the  render service to send the request on to
* On rendering a template the front controller needs to discover the service to perform the render operation - store a set of all the existing template paths and the service that handle them?

