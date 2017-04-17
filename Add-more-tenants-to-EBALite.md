We often need to add additional bundles to an existing EBALite instance, for example, to set up the test environment on a production EBALite instance, or in a multi-tenant environment.  Usually, we only need to add one more Jar, custebalite1way jar because all other jars can be shared between different customers and environments.  Also we need to be careful not add jars that try to manage the same port (e.g. 443).  There should only be one jar that contains the http:engine configuration for a given port.  The following convention should be followed when doing so:

In general, out of all the bundles for EBALite, only the custebalite1way bundle should be made customer specific.  All other bundles should only have one instance each in the Karaf.
The bundle jar files should be organized as follows:  
The root of all the jar files is c;\ebalite_deploy
All jars, except for custebalite1way, should be immediately under this root.
For each customer, there should be a directory immediately under the root.  The directory name should be the customer name as defined in the customer.properties.
Under each customer directory, there should be two folders, one named prod and the other uat (lower case).

c:\ebalite_deploy
  | 
  |  etmsListener.jar
  |  ebalite.jar
  |  ebaliteadmin.jar
  |
  + cust1
  |      |
  |     + prod
  |      | 
  |     + uat
  |
  + cust2
         |
        + prod
         | 
        + uat

Only the custebalite1way jar file should contain the customer and environment names, e.g. custebalite1way_cust1_uat-x.x.x-SNAPSHOT.jar.  The other jars should have the generic name: ebalite-x.x.x-SNAPSHOT.jar.

Modify the MANIFEST.MF file under META-INF directory of the jar file:

Append or replace a differentiator at the end of the Bundle-SymbolicName.  For example, if the new bundle is for UAT, then append _uat at the end.  If it is for a multi-tenant instance,  then append _xyz, or _xyz_uat at the end, where xyz is the customer name.

Make similar change to the Bundle-Name as well, though it is just for better usability when list the bundles in Karaf.

Rezip them into a jar file. add the proper suffices above (_uat, _xyz, or _xyz_uat) at the end of the jar file name, before the version number: e.g. custebalite1way_nisource_uat-0.5.7-SNAPSHOT.jar

If it is for a multi-tenant instance, then add a folder in ebalite_deploy folder, xzy.  If it is for UAT, then add folder uat inside xyz.  Put the renamed jar file above into this folder.

In Karaf, use ssreplace cust xyz uat to reinstall the bundle for customer xyz and uat.