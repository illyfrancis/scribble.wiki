## Work Streams

### 1. Core Logic

Further breakdown by messages
* UTR 1, 2 or .. 7

Or breakdown by type
* Trade transactions
* MF trade transactions
* Corporate action transactions

Capture design approach for each breakdown and success criteria?

### 2. Event Source Adapters

Need to filter and/or transform each input data and supply that to the Core system. 
The source system involved are:
* RTCR
* FX Away
* MFPS
* Infom(?) - depends on UTR 5 handling

For each system identified, (may) need an adapter (or wraper?) with filter/transformer. The actual integration with respective systems are the concern of the [next](Utr-design#3-integration).

### 3. Integration


***

#### Core

* Generation of UTR ref id and mapping from tx id(s)
* Creation and dispatch UTR messages to SEB

#### Adapters

***

#### How to handle things?

* Message loss?
* Exception