### Need these questions answered
* SEB Client Cash Account Number - derived from a UAF lookup
    * What is the rule? Is it the L60 account number for A account?

### Re-list assumptions from BRD
* Need to list them out, just in case BRD changes later

### Assumptions

#### Transaction Id
* The transaction Ids are consistent in its type
* That is, if the transaction Id is based on a particular system's reference Id (e.g. SONIC etc) the associated transaction Id must be specified with the same system's reference Id (e.g. SONIC)
* ???? how to specify this ????

#### RTCR ?
* The source of the transaction information is RTCR and RTCR only
* Each transaction records sourced from RTCR must have (in addition to other transaction information)
    * unique RTCR Id
    * transaction Id (in addition to unique RTCR Id)
    * associated transaction Id
        * this is the other leg of transactions
    * related account number (full 11 digits)
* The transaction Ids are consistent in its type
    * that is, if the transaction Id is based on a particular system's reference Id (e.g. SONIC etc) the associated transaction Id must be specified with the same system's reference Id (e.g. SONIC)

#### UAF?
* Given an account number, UAF can determine if the account belongs to SEB client (should be extendable to accept client id???)
    * Need example??? 
        * A Account 101 -> Yes, 
        * B Account 203 -> Yes, 
        * Account 211 -> No,
        * etc
* Given an account number, UAF can indicate the account types according to "cash-away" types (e.g. A, B or C)
* Given an account number, UAF can provide related "cash-away" account number(s)
    * For example, 
        * Given account number of type A, UAF is expected to return an account number for type B and/or account number for type C
        * Given account number of type B, UAF is expected to return an account number for type A
        * Given account number of type C, UAF is expected to return an account number for type A
* Assumed that the preceding capabilities are provided as callable/executable functions (NOT just some database tables containing these information that has to be queried by UTR)
* Assumed that the functions executes and performs according to NFR where NFR is to be defined later

#### FX Away
* Each message sent from FX Away to UTR will contain associated transaction Id and account number
* Relating to UTR 2 and UTR 3 flows, the assumption is FX Away system emits required information (e.g. FX required indicator etc) via message queue

#### MFPS
* 

#### UTR Message Types
* Need guidance on UTR message type
    * have distinct message types for each UTR1, 2, etc
    * or just one?

#### Posting of Provisional Cash Transaction
* As of 1 Aug, the requirements are still under discussion from the business
* The detail of the handling of provisional transaction **may** have an impact on the rest of the design

#### UTR 1 Flow

#### UTR 2 Flow
* The static database described in BRD is managed and maintained external to UTR
* The static database can determine the "contractual/actual" indicator from an account number with transaction type (RVP or DVP)
* The transaction information from RTCR contains (corporate actions receivable/payable cash transaction)
    * FX required indicator
    * Withholding Agent indicator
* R/P - Receivable/payable, it is the transaction created by action world for an income or reorg payment and the transactions will flow through to RTCR (confirmed by Barb R)

#### UTR 5 Prov Flow

Conversation with Barb on 29th July but this is no longer true...

> Q: For URT 5 Prov section, it appears there's no description for what to do 
>    with the incoming message from SEB. Is this correct or has it been updated 
>    since the last distribution of the document?
>
> A: no - no action is needed when a utr 5 prov is received - we already paid the 
>    account - what i need to change here however is the comment at the end of the
>    sentance - "and bbh can now settle..." - change to "and now bbh can consider 
>    the transaction complete"

## From page 9

### UI Requirements
* Who are the users?
* Level of ACL to manage?

#### Assume ?
* Further analysis and detailed requirement will be provided in due course

### Alert/Monitoring
* From BRD,
    * Have an alert process to generate a warning if UTR 4 or UTR 4 PROV have been sent but UTR 5 or UTR 5 PROV have not been received
* Who to alert?
* When to alert? - what is the condition?
* How? Is it an UI?
* How to set up?

#

## Message creation

* Generally speaking I assume that when the transaction record is created for account B/C there will be corresponding transaction created for account A and both of those transactions will flow through to RTCR
* And I expect that each transaction records will hold the transaction reference id of the corresponding account's transaction
    * For example, the transaction for Account B will hold the transaction reference id of the transaction for Account A 
    * also the reverse is true, that is the transaction for Account A will hold the transaction reference id of the transaction for Account B
* When both of the transactions (B/C and A) are known to UTR the inital UTR 1 message may be created

## External dependencies
* Availability of MQ resources

## Assumptions on NFR (lowest priority)
* Transaction volume
* the number of SEB's clients, or the number accounts for SEB's business
* For capacity estimates/planning etc
    * Redundancy
* Latency and throughput requirements