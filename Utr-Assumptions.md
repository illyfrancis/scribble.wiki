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
* The transaction Ids are consistent in that if it is based on a particular system's reference Id (e.g. SONIC etc) the associated transaction Id must be specified with the same system (e.g. SONIC)

#### UAF?

* Given an account number, UAF can determine if the account belongs to SEB client (should be extendable to accept client id???)
    * Need example??? Account A -> Yes, Account B -> Yes, Account X -> No etc
* Given an account number, UAF can indicate the account types according to "cash away" types (e.g. A, B or C)
* Given an account number, UAF can provide related "cash away" account number(s)
    * For example, 
        * Given account number of type A, UAF is expected to produce an account number for type B and/or account number for type C
        * Given account number of type B, UAF is expected to produce an account number for type A
        * Given account number of type C, UAF is expected to produce an account number for type A
* Assumed that the preceding capabilities are provided as callable/executable functions (NOT just some database tables containing these information that has to be queried by UTR)
* Assumed that the functions executes and performs according to NFR to be defined later

#### Other

* Assume each UTR messages have distinct message type