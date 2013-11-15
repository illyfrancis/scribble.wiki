### Given that,

There are three [lifecycle](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Lifecycle_Reference) phases:

- clean
- default
- site

And within each lifecylcle, there are multiple phases.

- clean
  - pre-clean, clean, post-clean
- default
  - validate, initialize, ... , compile, ... , test-compile, ... , test, ... 
  - package ...
  - integration-test ...
  - verify
  - install
  - deploy

### Questions

1. when invoking a *goal*, can it be skipped? E.g. can `test` be called without it invoking `compile`?
2. for multi module projects, how does it manage dependencies between modules? does it `install` sub modules first?
3. how does maven manage `SNAPSHOT` etc versioning? what's the best practise?
4. not clear on built-in lifecycle bindings, refer to [this](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Built-in_Lifecycle_Bindings)
5. What is WAR overlays? When to use it?
6. how to publish source
7. where to generate javadoc and produce artifacts
8. Where to define remote repository and best practise?
9. how to structure jenkins with maven for pipeline views
10. usage of mvn release plugin, haven't had much use before
11. can `classifier` in coordinates be used to produce two builds of the same? refer to book 'definitive guide to maven' chapter 9.5.1