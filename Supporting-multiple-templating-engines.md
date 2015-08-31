# Front controller service

* Implement the same api as the render service
* Support a set of 1+ render services which each use a single engine to render templates
** Render services announce themselves to the front controller together with the type of template they support. 
* On receiving a template file the front controller service uses the content type of the request to select the 
