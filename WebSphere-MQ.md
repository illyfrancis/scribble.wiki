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