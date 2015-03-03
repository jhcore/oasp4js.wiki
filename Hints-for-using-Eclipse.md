## How to use Eclipse for Javascript and survive ;)

As of 2014 Eclipse still has big problems with working with [Javascript](http://stackoverflow.com/questions/3131878/how-do-i-remove-javascript-validation-from-my-eclipse-project) [files](https://bugs.eclipse.org/bugs/show_bug.cgi?id=317249).

With default settings, after importing oasp4js-sample project, due to endless validation and memory problems, your Eclipse will probably die.

### Quick solution
The solution is to exclude all third-party .js libraries (mostly quite big files) from being analyzed. It may be possible to do through the usual Properties-setup (Project Properties -> Javascript -> Include Path) - but I haven't succeeded, so here is a quick solution:

* disable Automatic Builds (Project -> Build Automatically OFF)
* import the oasp4js-sample project
* edit the .settings/.jsdtscope file, so under ``<classpath>`` it contains only

> `` <classpathentry kind="src" path="app" excluding="bower_components/"/> ``

* enable the Automatic Builds back

See also issue #24 - AngularJS plugin.