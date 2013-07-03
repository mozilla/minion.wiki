### New tools

* Integrate with Arachni
* Integrate with w3af

### Existing tools

* Allow the ZAP plugin to be configured with a session cookie
* Allow the ZAP plugin to be configured with credentials for a login form
* Allow the ZAP plugin to be configured with credentials for HTTP auth
* Allow the ZAP plugin to be configured with credentials for Persona

### Wordpress related

* Check if a site is powered by wordpress. Abort if not. Can be used as the first plugin in a workflow that runs Wordpress specific sites.
* Check if a site has a wordpress admin area that is publicly accessible
* Check if a site has a wordpress readme.txt exposed
* Check if a site has a known vulnerable wordpress installation

### Mixed Content

* Use PhantomJS to spider a site for Mixed Content

### SSL

* Check if a site redirects to SSL if it also listen to https
* Check if a site is vulnerable to the BEAST attack
* Check if a site is vulnerable to the CRIME attack
* Check if the site has a redirect chain that goes from HTTPS to HTTP to HTTPS
* Do checks similar to https://www.ssllabs.com/ssltest/analyze.html

### CSP

* Check if a site is sending out the old X-Content-Sec... headers
* Check if the CSP policy is properly formed
* Check if the CSP policy makes sense
* Check if the CSP reporting URL works (post an empty or minimal report?)

### Django

* Check if a site has a Django admin area publicly open
* Check if a site runs in Django development mode (are there specific debug URLs enabled? Does the site dump a stack trace in case of an error?)

### Server Plugins

* NAMP Plugin
* Blacklist-software plugin (find whether server is running a specific outdated java or nginx)
* Server plugins (attack/find common misconfiguration?)
