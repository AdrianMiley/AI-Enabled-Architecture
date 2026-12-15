---
title: Principles
description: Explains the purpose of Architectural Principles within an Architectural Framework and the underlying principles for defining them.
parent: Architecture For Architecture
layout: default
nav_order: 1
---
#   Architectural Principles

Architectural Principles mean different things in different contexts.

To a Solutions Architect they may include statements about the technology that will be used. To a Data Architect they may include statements about denormalisation or database organisation; to a Network Architect they may include statements about routing mechanisms or authentication and so on. Irrespective of what type of architecture is being produced the reasons and principles underpinning the architecture are pretty similar.
Architectural Principles are critically important in any Architecture (not just Information Technology) because The main purpose of an Architectural Principle is to set a policy for governing the processes of developing, implementing and testing the architecture.

At the Enterprise level Architectural Principles are also about defining the rules that govern the behaviour between sub-domains within the overall environment whilst leaving as much wriggle-room as possible for each Sub-Domain Architect2 to define “fit for purpose” systems.

## Handing Out "Architectural Waivers"

In an ideal world each new architectural initiative would be a green-field project and everything that existed before can be ignored. Unfortunately the opportunities to do that are few and far between and for the majority of us there will be a whole mess of existing business applications and systems that will either need to be integrated into the proposed architectural framework or deprecated once a replacement is in place.

The choices we have are either (1) make the Architectural Framework flexible enough to accommodate what already exists or (2) carry out a planned migration so that the existing systems are conformant with the target architecture or (3) specifically allow just that component to be non-conformant.

The second option is always the desirable path but sometimes option (3) has to be taken because of other business pressures. If so then we need a formal means of deferring conformance – namely the Architectural Waiver.

There are only really three things to say about Architectural Waivers, which are:
- Waivers should be handed out when an exception to the rule isn’t desirable. The problem with an exception to the rule is that it becomes part of the rule so is becomes acceptable practice for every one else as well. This may not be what we want.
- Whenever a waiver is asked for then a divergence / convergence plan should be produced to explain how the non-conformance will affect other components of the architecture and what will need doing in the future in order to conform to the Architectural Framework.
- Once convergence is achieved then there should never be a need for that component to ever diverge from the Architectural Framework again. Only legacy (pre-existing) functionality can ever be non-conformant and there is never a need to new functionality to not conform to the Architectural Framework. Hence, once convergence is achieved Architectural Waivers are no longer required.

## What Are Not Architectural Principles

In addition to describing what an Architectural Principle is we should also mention what an Architectural Principle shouldn't be. They are not:
- Business Requirements which are a result of Business Analysis and define the Business Processes that are to be supported. An Architectural Principle should not be tied to a particular Business Process because obviously if the business re-organises itself (which they do a lot) and the process changes then the Architectural Principle becomes invalidated as well. As with Morals & Ethics, Principles should not be that easily discarded
- Development Approaches - some "architectures" such as Model Driven Architecture (MDA) are really just describing the software development process and this should always be left to the implementers to decide how they want to do it.
- Ambitions - Architectural Principles may be ambitious but should define intent not ambitions because ambitions (1) may not be realistic and (2) even if realistic are just "nice to do" rather than "must do". Ambitions are definitely Design Guidelines.
- Service Level Agreements and other contractual obligations between the IT function and other parts of the business. Most of these are operational in nature so should be left to the people who are going to run the systems to agree them with the rest of the business.
- Business Mission Statements – statements like “The systems must support the business requirements” or “The IT will be aligned with the business” are both “bleeding obvious” and pointless statements. Every business area (Accounting, Human resources, Sales & Marketing) exists to support the business and Information Technology is no different so why bother saying it!

This isn’t to say that the Enterprise Architect should not be concerned with any of these areas (because they are all of interest and might inform the choices being made) but rather that none of these things should be encapsulated in an Architectural Principle.

