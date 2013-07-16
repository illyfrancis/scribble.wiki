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
* Example types:
    1. Queues
    2. Channels
    3. Topics
    4. Queue Manager
    5. and more (there are 12 types of objects)

* Objects have names up to 48 chars long (20 chars for channels) and case-sensitive
* A queue called `queue.abc` is different from a queue called `QUEUE.ABC` - and both of these can be defined on a queue manager, but shouldn't because it's confusing.
* Objects have attributes or properties that define the behaviour when they are used
* Some objects have subtypes, which have different sets of props. e.g. the `CONNAME` is an attribute of `SENDER` channels but not of `RECEIVER` channel

##### Queues
* Types
    * Local queue - only place where message are physically stored. all other queue types must be defined to point at a local queue
    * Alias queue - a pointer to a local queue (usually) for convenience for a different applications to use diff names for the same real queue. Alias queue can be used as a pointer to a topic for publish/subscribe applications
    * Remote queue - another type of pointer. the remote queue definition describes a queue on another queue manager. Application ***cannot*** read messages from remote queues
    * Model queue - a template, can be used by an application to dynamically create a real queue. often used to create a unique queue for reply messages and then the queue is automatically deleted when the application ends.
    * Dynamic queue - these queues are created by the process of opening a model queue. They are real queues but cannot be explicitly created through admin interfaces.
        * Two types:
            1. _temporary dynamic queue_ (TDQ) - automatically deleted when the application that caused it to be created ends
            2. _permanent dynamic queue_ (PDQ) - survives the creating application and can be reused by another application
