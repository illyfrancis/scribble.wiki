Updates to BRD
--------------

1. Clarify the assumption on multiple accounts structure and identify the system that manages accounts life cycle
* Describe the linkage / association between accounts -> transactions (for each type)
    - and identify which system/component is responsible for maintaining
* Describe the association between transactions (which field identifies etc)
    - and also identify which system/component is responsible for maintaining that relationship
* Refine the current BRD to describe (per UTR messages 1-7) the condition/rule that initiates each transmission
    - identify the account type (A,B or C) that is triggering
    - identify the source systems in each case
    - instead of seeing it as ETL, describe in terms of event
        - the source systems may be an extension to existing component or a new sub-component implementing the rule/condition identified above
* Remove reference to ETL

Design to produce
-----------------

* Define messages for each flow between the source system and UTR
* Break up UTR component (not part of BRD?)
