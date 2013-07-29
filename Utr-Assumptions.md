### List assumptions as per BRD
* Need to list them out, just in case BRD changes

### Assumptions

#### RTCR ?

* The source of the transaction information is RTCR and RTCR only
* Each transaction records sourced from RTCR must have (in addition to other transaction information)
    * unique RTCR Id
    * transaction Id (in addition to unique RTCR Id)
    * associated transaction Id
        * this is the other leg of transactions
    * related account number in full (11 digits)

#### UAF?

* Given an account number

#### Other

* Assume each UTR messages have distinct message type
