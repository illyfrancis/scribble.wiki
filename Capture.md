### Questions
* What's the current business process?
    * for message capture
        * assumption is InfoM
    * manual process, via fax? receiving excel?
    * other than FpML what message format does the current process accept?
    * what securities/instruments/security types etc are being handled?
        * interest rate swap (IRD), CDS, CDX, CXT/CDT
        * what else?
* Who's the domain expert?
* Who's the business analyst? and can we have access?
* How do the clients send the messages through? or how does it arrive at BBH?
    * assuming a message, how does it arrive at BBH incoming MQ? 
        * via private network?
        * SWIFT network? (how does it work? Can InfoM explain?)
    * fax (in a form? letter? structured/unstructured?) -> manual input?
    * ftp? (what file types? Excel?)
* **Q for Infom** - it is stated that the cost of adding a new FpML client is ~$60k. What effort goes into
InfoM to support a new client?
    * Is it mainly the mapping exercise?
    * Is there a limit in the tools capability? or it's just manual intensive?
    * How are the message channels configured? or will be configured? Is it per client? per message type? or combination of both?
    * **Q for biz** - other than the cost, is there any other limitation with InfoM solution/approach? e.g. is the performance an issue?
* What is a typical lifecycle of FpML transaction? create, novate, termination etc)?
    * Do we have FpML expert who can give an example using interest rate swap?
    * Is there an element/attrib in FpML message indicating the state?
        * i.e. given a message, how do we identify the state of the message? (create/novate/terminate etc)???
    * What happens now?
* Will the business specify the BBH standard message


#### Parsers
* http://supercsv.sourceforge.net/ (**Looks promising**)
* [Apache Commons CSV](http://commons.apache.org/proper/commons-csv/)
* http://code.google.com/p/jcsv/wiki/CSVReader
* http://opencsv.sourceforge.net/

#### ???
* XMLBeans - http://xmlbeans.apache.org/
    * [Getting started](http://xmlbeans.apache.org/docs/2.0.0/guide/conGettingStartedwithXMLBeans.html)
* Notes on JAXB - http://stackoverflow.com/a/1362152
    * JAXB reference implementation - https://jaxb.java.net/
    * MOXy - http://www.eclipse.org/eclipselink/moxy.php
    * JaxMe - no where to be seen
    * Spring O/X 
        * http://static.springsource.org/spring/docs/current/spring-framework-reference/html/oxm.html
        * http://static.springsource.org/spring-ws/site/reference/html/oxm.html
        * [blog with example](http://united-coders.com/phillip-steffensen/spring-module-oxm-a-new-feature-of-spring-framework-30/) - OXM uses JAXB, XMLBeans etc underneath
    * XStream ?
* Java Bean to Java Bean mapper - http://dozer.sourceforge.net/

### Resume 

* http://www.devbistro.com/resumes/sabrock
    * Bank of New York Mellon - WTX