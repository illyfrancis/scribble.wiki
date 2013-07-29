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
    * related account number (full 11 digits)
* The transaction Ids are consistent in that if it is based on a particular system (e.g. SONIC etc) the associated transaction Id must be specified with the same system (e.g. SONIC) throughout.

#### UAF?

* Assumed that the following assumptions are provided as callable/executable procedures (NOT just some database tables containing these information that has to be interpreted by UTR)
* Given an account number, UAF can determine if the account belongs to SEB client (should be extendable to accept client id???)
    * Need example??? Account A -> Yes, Account B -> Yes, Account X -> No etc
* Given an account number, UAF can indicate the account's "cash away" account types (A, B or C)
* Given an account number, UAF can determine accounts 

#### Other

* Assume each UTR messages have distinct message type
