=== Import projects into workspace

1. Import oasp4j (as external model -> maven)
2. Import oasp4j-sample (as external model -> maven)
3. Import oasp4js-sample (create project from existing sources): 
_File->Import project.._

=== Install the server

1. Set up a maven task for oasp4j clean install
2. Set up a maven task for oasp4j-sample clean install (with a prerequisite clean build of oasp4j)
_Run->Edit configurations.._
3. Run the oasp4j-sample clean install

=== Start & test the server-war

1. Configure a tomcat run configuration
_Run->Edit configurations..->Tomcat Server_ 
2. Add the exploded oasp3js-war to the artifacts 
_Deployment tab_    
3. Name the application context "oasp4j-example-application"
4. Run the configuration
5. Test the application at http://localhost:<port>/oasp4j-example-application/