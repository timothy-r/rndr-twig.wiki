For twig at least the store loader interface accepts just the template 'path' as the key to access the raw template contents, so different language versions of a template would need to be stored using different paths. 
Eg.
* template_one_en.html, template_one_fr.html
* templates/en/one.html templates/de/one.html


