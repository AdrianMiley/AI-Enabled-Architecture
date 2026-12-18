---
title: Architecture Purpose
parent: What Is Architecture?
layout: default
nav_order: 0
---
##  What Is The Purpose?

Everything should have a defined purpose that explains why that thing exists and is being maintained and that purpose is specific to that thing.

>   Note: In Agile Development this might just be defined as an "Epic Story" or the "ReadMe" file in a Source Code Repository.

The Purpose is usually the first document produced when setting up a new repository and, depending on what is being managed, might be based on a...
- **Program Definition Document** aligning multiple related activities and operational changes around long-term strategic outcomes.
- **Product Requirements Document** defining some new business capability that will be delivered to customers 
- **Project Initiation Document**

However, irrespective of the initiation source the Purpose should contain approximately the same informations to answer the basic Interrogative Questions...
|       | Summarizes                                                                                                       |
|-------|--------------------------------------------------------------------------------------------------------|
| Who   | A list of stakeholders whose needs are being met                                                       |
| What  | A short description of what is intended to be achieved - The Objective                                 |
| When  | Major milestones and timelines                                                                         |
| Where | Some statements (or a diagram) describing the context that the application will operate in - The Scope |
| Why   | The problem statement, business case, business benefits or value proposition that will eventually be provided                                                                                                      |
| How   | Deliverable artefacts, success criteria and outcomes that allow us to show progress towards "What"                                                                         |

Of course, not all of these may be known in advance and may evolve as business requirement change so, like any other part of an Architecture or Development Framework, the Prupose may also change over time. 

##  Before You Start

##   How multiple Purposes fit together

Think of them as nesting rather than competing: a program sets the strategic umbrella, product definitions keep the actual offering coherent for customers, and PIDs keep each discrete build or migration on track. 
In smaller teams or agile setups, you'll often see lightweight versions (or a PRD + brief charter) instead of heavy formal documents.

##  What not to include

Although it's tempting to include a lot of technical detail in the Purpose document such as technology used, repository structure and details on how to maintain the contents it's better to exclude this detail.

It's fair enough to mention that an application manages Relational Data (which presumably means on RDBMS is going to be used) but few people will need to know whether Oracle, DB2, MySQL or any of the other mainline relational database solutions is the underlying database technology. 
In many cases, with the various data Access Libraries that are available in most Technology Platforms, these decisions are both irrelevant to most people reading through the Purpose and could even change over time.  

Technical implementation information, in particular, should be kept elsewhere in a "build configuration" if it's likely to change over time.

With the increased use of Response Augmented Generative AI (RAG-AI) 