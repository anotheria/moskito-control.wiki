h1. Running locally 

You can build moskito-control/ui module and place it under ROOT.war in any servlet container of your choice. However, when you build moskito-control from develop or master, it won't contain a config. You will need to add your own:
* Easy way: copy moskitocontrol.json to ui/src/main/resources before building or
* Professional way: 
** create moskito-control-configuration in the HOME_DIR of your tomcat.
** put moskitocontrol.json and other configs you need in this directory (i.e. slack or psql configs).
** edit file ```conf/catalina.properties``` and add moskitocontrol.json to the classloader, i.e.
```
common.loader="${catalina.base}/lib","${catalina.base}/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar","${catalina.home}/moskito-control-configuration"
```