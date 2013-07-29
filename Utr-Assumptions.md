### List assumptions as per BRD
* Need to list them out, just in case BRD changes

### Assumptions

* The source of the transaction information is RTCR and RTCR only
* Each transaction records sourced from RTCR must have (in addition to other transaction information)
    * unique RTCR Id
    * transaction Id (in addition to unique Id of RTCR)
    * associated transaction Id
        * this is the other leg of transactions
    * related account number in full (11 digits)


* Given an account number (

* Assume each UTR messages have distinct message type
