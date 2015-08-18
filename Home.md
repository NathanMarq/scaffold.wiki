## ANGULAR-EXPRESS SCAFFOLD ##

This is a fully fitted server setup with Angular, NodeJS/Express, and Bootstrap.
It is meant to be used as a starting point for webapps, so you can get to working on
your actual app faster.

### System Configs ###

* Uses Grunt Watch, which can be fully appreciated with the [LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei/details) plugin in Chrome

**Server Side Dependencies:**
* nginx
* Upstart
* Monit
* Node
	* Express
	* Supervisor

These are all installed when the provisioning bootstrap file runs.

**Front End Dependencies:**
* AngularJS
* Grunt
* Bower
* phantomjs
* tape

Versions of all of these can be found in the www/package.json file and the www/public_src/libs/bower.json file.
