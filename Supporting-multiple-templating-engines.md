# Front controller service

* Implement the same api as the render service
* Support a set of 1+ render services which each use a single engine to render templates
* When adding a template file discover which render service to send the file to
** Or send to them all and let them decide
* When rendering a template, discover which render service supports the request (by path?)

