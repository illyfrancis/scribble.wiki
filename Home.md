#### Scala Books

* Akka in Action (Manning) - intro chapter 1 (done)
* Akka Essentials (reading it)
    * Download [examples](http://www.packtpub.com/code_download/10503) for the book

#### Scala Tutorials

* [Scala School](http://twitter.github.io/scala_school/index.html)
* Blog on [parser combinator](http://henkelmann.eu/2011/01/13/an_introduction_to_scala_parser_combinators)

#### Actors

* Very good presentation on infoq [Actor thinking](http://www.infoq.com/presentations/Actor-Thinking)
    * ring list example around 0:24:00 
    * use if as object-capability security (27:00)
    * *** NEED TO WATCH AGAIN - was falling asleep !!! ***

#### Akka/Scala Actor

* http://scala-topics.org/basics-of-actors-in-scala-akka-part-1/

#### Akka Typed Actor

* Based on Active Object pattern
* Akka uses dynamic proxy classes in JDK to implement the proxy pattern
    * more on [Dynamic Proxy Classes in JDK](http://docs.oracle.com/javase/6/docs/technotes/guides/reflection/proxy.html)

#### Akka presentation
* http://www.infoq.com/interviews/boner-akka

#### Akka questions

* Are the number of actors specified/configured in router actor definition bounded by dispatcher config?
    * e.g. if RoundRobinRouter with 5 actors defined within a dispatcher config of max 4 threads with pool size factor of 1, hence max thread of 4, can there only be at most 4 actors? or is the assumption that there's only one actor per thread invalid?

#### Akka Essentials (Book)
* [blog](http://www.akkaessentials.in/)

#### Java

* Lambda
    * [presentation](http://www.youtube.com/watch?v=X2MtmIa7YSs) by Brian Goetz(?)
        * worth re-watching
        * comparing example around 0:48
    * [Jump-starting Lambda programming](http://www.youtube.com/watch?v=bzO5GSujdqI)

* From Java 8, abstract class can be done with interface (with default methods)

* ForkJoinPool
* ThreadPool in EE Container
* Invokedynamic, medthod handle
    * [invoke dynamic](http://stackoverflow.com/questions/6638735/whats-invokedynamic-and-how-do-i-use-it)
    * Oracle [documentation](http://docs.oracle.com/javase/7/docs/technotes/guides/vm/multiple-language-support.html)
    * [Another method handles & invokedynamic](https://wikis.oracle.com/display/HotSpotInternals/Method+handles+and+invokedynamic)