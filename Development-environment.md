## Getting Source (for Eclipse)

Following setup guide is for Eclipse, but shouldn't be very different for others. Before you start make sure you have Maven and EGit plugins for Eclipse installed.

Clone github repo (use your own fork) form command line:

``
git clone git@github.com:elasticinbox/elasticinbox.git elasticinbox
``

or from Eclipse:

1. File > Import > Git > Projects form Git > Clone…
1. Enter ``git@github.com/elasticinbox/elasticinbox.git`` (protocol SSH)
1. Chose destination folder and Finish

Now import Maven project:

1. File > Import > Maven > Existing Maven Projects
1. Select path where you cloned git repo into
1. You will need only following packages:
![MVN Packages](http://elasticinbox.com/mvn-packages.png)

Finally, update Eclipse with local git repo info:

1. Select all elasticinbox packages in Package Explorer
1. Right click on selection > Team > Share Project… > Git
1. Check "Use or create repository in parent folder or project" and click Finish

Done!

## Building

ElasticInbox uses OSGi bundles and [Pax Tools](http://team.ops4j.org/wiki/display/ops4j/Open+Participation+Software+for+Java). To build from source you will need Maven 3 and:

``
mvn clean install
``

If you would like to build and run (skipping integration test) use command below. By default it will run using Equinox. Change profile (-P) to use Felix. For profiling use "visualvm" profile.

``
mvn clean install pax:provision -DskipITs -P[visualvm|felix|equinox]
``

For integration tests run:

``
mvn clean integration-test
``

_Note: Currently integration tests only REST APIs and requires local Cassandra setup._

To build package (package will be available at /assembly/target):

``
mvn clean package -Passembly
``