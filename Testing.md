### Contract and Collaboration tests

- A *stub* in a collaboration test must correspond to an expected result in a contract test
- An expectation in a collaboration test must correspond to an action in a contract test

This provides a *systematic* way to check that *your code* remains in sync with the implementations of *the component you are mocking*

> via JB Rainsberger, GOOS mailing list, "Unit-test mock/stub assumptions rots", 15 March 2012

> The actual [thread](https://groups.google.com/forum/#!topic/growing-object-oriented-software/hcFNZP4OEWo)

Also related fro Martin Flowlers [bliki](http://martinfowler.com/bliki/IntegrationContractTest.html)

### Other topics

#### Integration test

- http://zeroturnaround.com/rebellabs/the-correct-way-to-use-integration-tests-in-your-build-process/

#### Integration test with Arquillian and WAS

- [link](https://community.jboss.org/thread/155524?start=15&tstart=0) but not sure if there's a solution...
- [this](https://docs.jboss.org/author/display/ARQ/WAS+V8.0+-+Remote) is the documentation linked off from the blog above. it sounds like should work...
- https://github.com/arquillian/arquillian-container-was
- more recent blog about WAS container with Arquillian [here](http://arquillian.org/blog/2013/07/22/arquillian-container-was-1-0-0-Alpha1/)

> some [notes](http://stackoverflow.com/questions/15518148/maven-javaee-api-vs-jboss-javaee-6-0) about JEE6 api dependencies
> and also in getting started [guide](http://arquillian.org/guides/getting_started/)
> and some [other](http://stackoverflow.com/questions/3424207/testing-against-java-ee-6-api) blog

#### Rest testing

- with [rest-assured](http://code.google.com/p/rest-assured/)

#### Rest testing with spring RestTemplate

- http://spring.io/guides/tutorials/rest/4/
- look at the next part for security testing also

#### Rest testing with code coverage

- http://sonarqube.15.x6.nabble.com/IT-Testing-code-coverage-with-Jacoco-td5006840.html
- http://stackoverflow.com/questions/17433046/integration-test-of-rest-apis-with-code-coverage
