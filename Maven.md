## How to structure/run integration test

http://docs.codehaus.org/display/MAVENUSER/Maven+and+Integration+Testing

http://maven.apache.org/surefire/maven-failsafe-plugin/

Some more text near the middle of this post
http://stackoverflow.com/questions/1399240/how-do-i-get-my-maven-integration-tests-to-run

http://antoniogoncalves.org/2012/12/13/lets-turn-integration-tests-with-maven-to-a-first-class-citizen/

http://www.javacodegeeks.com/2013/01/running-unit-tests-and-integration-tests-separately-with-maven-failsafe-and-testng.html

## Maven & RAD

https://www.ibm.com/developerworks/community/blogs/nfrsblog/entry/using_maven_integration_tools_in_ibm_rational_application_developer_a_two_part_video_series2?lang=en

## Maven for EAR

There are multiple SOs and blogs:

- [most relevant](http://stackoverflow.com/questions/1134894/maven2-best-practice-for-enterprise-project-ear-file)
- http://antoniogoncalves.org/2009/10/23/because-i-always-forget-how-to-use-maven-ear-plugin/
- [a litte out of date?](http://stackoverflow.com/questions/6829961/create-complete-ear-project-with-maven-and-eclipse-helios)

General theme is, either generate it using `archetype:generate` then pick something like 'org.jboss.spec.archetypes:jboss-javaee6-ear-webapp'.

This kinda works but JBoss specific.

The most valuable info relating back to WAS is this:

- http://pic.dhe.ibm.com/infocenter/rsahelp/v8r5/index.jsp?topic=%2Fcom.ibm.etools.maven.doc%2Ftopics%2Fmaven_intro.html

Especially the section on how to setup WAS in local repo & recommendation on how to set up pom.xml for WAS.

- http://pic.dhe.ibm.com/infocenter/rsahelp/v8r5/index.jsp?topic=%2Fcom.ibm.etools.maven.doc%2Ftopics%2Fadd_libs_to_ear_lib_dir.html
- http://pic.dhe.ibm.com/infocenter/rsahelp/v8r5/index.jsp?topic=%2Fcom.ibm.etools.maven.doc%2Ftopics%2Fmaven_intro.html
- simpler example dealing with war only but good explanation [here](http://stackoverflow.com/questions/4176120/maven-java-ee-and-module-project-pom)

#### Need to look at this

- http://stackoverflow.com/a/15230037

## Check out Cargo

http://cargo.codehaus.org/