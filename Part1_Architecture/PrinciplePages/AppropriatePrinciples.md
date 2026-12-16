---
title: Principles Are Appropriate 
parent: What Are Principles?
layout: default
nav_order: 4
---
# Appropriate Principles

In order to produce a set of usable Architectural Principle is it is also important to have an understanding of the activities of the business (both current and future plans) and a realistic estimate of the resources that will be available. Defining an Architectural Principle without an understanding of how it will impact the business is a good way to pick a political fight with the business stakeholders.

For example, stating that "All data-items MUST be maintained through a single "Database Of Record" that will be the authoritive source for that data-item." is a sound Architectural Principle to ensure that the minimum of manual effort is put into actual data maintenance and provide consistency across the entire organisation.

However there may be many logistical and regulatory reasons why it is impractical to only have one copy of any data-item and, depending on the organisation, it may be necessary to replicate or distribute some information.
For example, consider the following scenarios:
- Some countries may have data protection legislation that restricts what can be done with "personal" data and where it can be stored which, in a global organisation, may make it unfeasible to gather all the personal data together in a single data repository.
- Or: 	The network latency of both New York, USA and Tokyo, Japan accessing high volatility information stored in the Bangalore, India data centre may cause some business activities to become unsustainable.
- Or:	Two business divisions want to maintain operational independence for some reason e.g. one of them might be a non-core business and sold-off in the future.
- Or:	Transaction throughput requirements may require some applications with a high data usage to locally cache data
- Or:	Some applications may have a significantly different view of the data required for their operation and may want it stored in a transformed "ready to use" state rather than do the transformation every time they access the information.

So, although we start with a single unambiguous Architectural Principle we must always recognise that even the most desirable principles may not be appropriate to our particular business and either ignore the principle or define any exceptions to the rule that may be required.

