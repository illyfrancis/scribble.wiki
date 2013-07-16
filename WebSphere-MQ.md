#### Overview

* intro [Youtube](http://www.youtube.com/watch?v=A1uPLyWNhfY)

#### Documentations
* WebSphere MQ Primer: An Introduction to ... (Redbook) [download](www.redbooks.ibm.com/redpapers/pdfs/redp0021.pdf‎)
* IBM online [help](http://publib.boulder.ibm.com/infocenter/zos/basics/index.jsp?topic=/com.ibm.zos.zmidwebs/zmiddle_114.htm)

#### Notes

##### Random stuff
* WMQ Queue Manager concept, is not avail in ActiveMQ - refer to [thread](http://activemq.2283324.n4.nabble.com/Queue-Manager-td2378416.html)
* ActiveMQ broker is sort of equivalent
* WebSphere MQ Explorer - shipped with MQ product, Eclipse based
* Management & monitoring
    1. via text commands - aka WebSphere MQ script commands (MQSC) into a console or scripting environment
        * e.g. command creates a queue with specified attributes
            `DEFINE QLOCAL(MY.QUEUE) DESCR("Teest Queue") DEFPSIST(YES)`
    2. Programmatic control is done with WebSphere MQ messages are sent to, or read from, well-known queues. The messages have documented formats, called the programmable command format (PCF), and many tools and products exist to create and use them.

##### Topology?
* Queue
* Queue Manager
* Queue Manager Cluster

##### What about WebSphere Message Broker?

#### MQ Primer

##### Messages
* Cosists of three parts
    1. MQ message descriptor (MQMD)
    2. Message properties (optional)
    3. Message data - limited to 100MB

##### WebSphere MQ objects
* E.g.
    1. Queues
    2. Channels
    3. Topics
    4. Queue Manager
    5. and more (there are 12 types of objects)

* Objects have names up to 48 chars long (20 chars for channels) and case-sensitive
* A queue called `queue.abc` is different from a queue called `QUEUE.ABC` - and both of these can be defined on a queue manager, but shouldn't because it's confusing.
* Objects have attributes or properties that define the behaviour when they are used
* Some objects have subtypes, which have different sets of props. e.g. the `CONNAME` is an attribute of `SENDER` channels but not of `RECEIVER` channel