---
title: What Are Processes?
parent: What Is Architecture?
layout: default
nav_order: 7
---
#   What Are Processes?

Processes specify an activity that the Organization or Application needs to perform in order to achieve a desired outcome. 
They describe the behavioural aspects that modify or process data.

At the highest Abstraction Level they might just be a statement of something that needs to be done such as:

> At the end of each business day the Account Auditor must reconcile all actual Account Postings against completed Financial Transactions 
> in order to verify that each Financial Transaction has been correctly posted to the appropriate Accounts.

This requirement implies that somewhere in the application there must be some method of doing that such as...

> The Account Reconciliation process compares all Actual Account Postings to the Completed Transactions and reports the differences between the two sets of records.

This, however, is just a *Summary of a Process* providing a basic description of what it does but doesn't really tell us anything about how the process should work, what inputs it requires nor what outputs it should produce.
For example, this might be...

```mermaid
---
title: Account Reconciliation process
---
flowchart
    Transactions[(Completed Transactions)]
    Posting[(Account Postings)]
    MatchingProcess[[Matching Process]]
    Matched[(Matched Transactions)]
    Unmatched[(Unmatched Transactions)]
    Mismatched[(Mismatched Postings)]
    ReportError[Report Error]
    ErrorReport@{ shape: doc, label: "Error Report" }
    
    Transactions --> MatchingProcess
    Posting --> MatchingProcess
    MatchingProcess --> Matched
    MatchingProcess --> Unmatched
    MatchingProcess --> Mismatched
    Mismatched --> ReportError
    ReportError --> ErrorReport 
```
This might then be expanded on to include definitions of...
- Each of the five data-sets that are used by the Process
- The actual algorithm used to identify which of the three output data-sets to put a Completed Transaction into after attempting to match it. 
- The layout of the Error Report that is produced in the Report Error activity
- Specific Error Messages that are to be reported
- What to do with Unmatched Transactions e.g. store for inclusion in the next execution of the Matching Process

How much detail we want to include depends on how much detail we want to communicate to stakeholders (which includes the Development Team) and what detail needs to be agreed with whom.
