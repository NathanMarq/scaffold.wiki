### System Configs ###

* "Watch" commands use Livereload, which can be fully appreciated with the [LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei/details) plugin in Chrome

**Server Side Dependencies:**
* nginx
* Upstart
* Monit
* Node
	* Express
	* Supervisor
	* Domain
	* log4js

These are all installed when the provisioning bootstrap file runs.

**Front End Dependencies:**
* Bower
* phantomjs
* tape

Versions of all of these can be found in the /var/www/application/package.json file and the /var/www/application/bower.json file.