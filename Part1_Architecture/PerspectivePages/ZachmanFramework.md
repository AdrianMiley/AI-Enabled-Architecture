---
title: Zachman Framework
parent: What Are Perspectives?
layout: default
nav_order: 1
---
#   The Zachman Framework

The [Zachman Framework](https://zachman-feac.com/zachman/about-the-zachman-framework) is probably the most famous and widely recognized work describing the different perspectives that potentially need to be described to form a complete architectural picxture of an Enterprise.

It focusses almost exclusively on defining a structured way of viewing and defining an enterprise from different perspectives and aspects i.e. it's an Ontology for classifying Artefacts that are created and maintained during the lifecycle of an Organization, Application or System.

| Perspective (Role)          |               What |                 How |                Where |                      Who |               When |                      Why |
|-----------------------------|-------------------:|--------------------:|---------------------:|-------------------------:|-------------------:|-------------------------:|
| Contextual (Identification) |     Inventory list |     Major processes |        Locations map |                Org units |     Business cycle |           Business goals |
| Conceptual (Definition)     |  Business entities |        Value chains |           Site model |         Stakeholder list |        Event model |      Business objectives |
| Logical (Representation)    | Logical data model |       Process flows |   Distribution model | Roles & responsibilities |       Timing rules |           Business rules |
| Physical (Specification)    |    Physical schema |  Application design |     Network topology |            System owners |          Schedules | Implementation rationale |
| Detailed (Configuration)    |  Table definitions |        Code modules | Deployment artifacts |     Component interfaces | Transaction timing |        Detailed policies |
| Functioning (Instantiation) |       Runtime data | Executing processes |     Production sites |             Active users |   Operational logs |        Measured outcomes |

The intent of the Zachman Framework was to represent the Stages (represented by the rows) of a process for converting abstract business requirements into functioning systems and applications.
For each Stage the columns represent the classical "*Interrogative Questions*" (from early Greek Philosophy) that need to be answered in order to form a complete unambiguous description of a complex idea or event.

I'll freely admit that I'm a big fan of the Zachman Framework if only to start a discussion with the various stakeholders regarding what needs to be included when designing an Architectural Framework and discussing.

##  The Interrogative Columns

The columns in the Zachman Framework represent the classical "*Interrogative Questions*" (from early Greek Philosophy) that need to be answered in order to form a complete unambiguous description of a complex idea or event.

Consider the following statement of something that needs to be done.

> At the end of each business day the Account Auditor must reconcile all actual Account Postings against completed Financial Transactions
> in order to verify that each Financial Transaction has been correctly posted to the appropriate Accounts.

Picking this statement apart we can immediately answer four of our Interrogative Questions...

|       |                                                                                                 |
|-------|-------------------------------------------------------------------------------------------------|
| Who   | Account Auditor                                                                             |
| What  | Reconcile all actual Account Postings against completed Financial Transactions                  |
| When  | At the end of each business day                                                                 |
| Why   | To verify that each Financial Transaction has been correctly posted to the appropriate Accounts |

This requirement implies that somewhere in the application there must be some description of what that activity involves such as...

> The Account Reconciliation process compares all Actual Account Postings to the Completed Transactions and reports the differences between the two sets of records.

With the addition of that named Process definition we now have a completed set of statements...

|       |                                                                                                 |
|-------|-------------------------------------------------------------------------------------------------|
| Who   | Account Auditor                                                                             |
| What  | Reconcile all actual Account Postings against completed Financial Transactions                  |
| When  | At the end of each business day                                                                 |
| Why   | To verify that each Financial Transaction has been correctly posted to the appropriate Accounts |
| How   | Execute Account Reconciliation process                                                              |
| Where | Financial Management                                                                                                |

##  The Abstraction Stages

The rows of the Zachman Framework represent the Abstraction Levels or Stages that an Application Development would go through when converting abstract Business Requirements into a functioning system and application.

Higher levels represent more abstract and generalised definitions of requirements and lower levels represent more detailed definitions of the same requirements. 
Lower levels add technical detail relevant to stakeholders interested in that level but is unnecessary for the higher level stakeholders to understand. (Effectively each higher-level Abstraction Level represents some degree of information hiding.)

Of course not every row is applicable to every Organization nor every Systems Development approach. 
Which Abstraction Levels are useful in a particular Architecture depends on the scope and complexity of the domain that the architecture is describing. 

In the extreme case of a very, very simple Application we might be able to go directly from the Contextual through to the Functioning levels without creating any artefacts in the intermediary levels.

At the other end of the spectrum we might have a Global Mega-Corporation with every Business Capability having multiple regional implementations configured for local regulatory requirements. This might well require the full set of all 36 cells to be supported.
This is because each Abstraction Level represents...
- "*Points of Verification*" in the Model Driven Engineering Process (which I'm also a big fan of) where generated Artefacts created at one Abstraction Level can be reviewed against the Artefacts maintained at the immediately higher or lower Abstraction Level.
- "*Points of Variance*" where we might want to insert alternative choices at one Abstraction Level for creating the artefacts at a lower Abstraction Level based on local configuration needs.  

##  The Cells

The Cells that exist at the intersection between each Abstraction Level and each Interrogative Question then represent a set of needs that some specific Architectural Artefact must satisfy.

These Architectural Artefacts are the [Products of Architecture](../ProductsPages/Products.md)

##  Shortcomings of the Zachman Framework

Although the Zachman Framework provides a very useful ontology for documenting the various Stages in an Architecture Development Process and the Interrogative Questions that should be answered in each Stage plus the Artefacts that should be defined in each intersection between those two dimensions it is completely silent on the critical questions of 
1. *How do we progress from one Stage to the next?* 
2. *How do we verify the correctness of the generated artefacts?*

These two questions cannot be ignored given that they are critical components for achieving eventual success.

This is why I think the Zachman Framework serves as a useful discussion document but is not suitable as a genuine ICT Architecture Framework. 
