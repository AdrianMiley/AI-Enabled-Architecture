---
title: Architecture For Architecture
layout: default
nav_order: 3
---
#   Architecture For Architecture

There are many architectural methodologies, such as The Zachman Framework and The Open Group Architecture Framework (TOGAF), that provide a comprehensive framework for developing and governing an Enterprise Architecture1 at all stages in its lifecycle from conception through to retirement (or a significant sub-set of those stages).

Most of the artefacts in these frameworks are predominantly management activities and the traditional Architects role of setting design patterns and drafting the application framework plays only a small role in this.

However an Enterprise Data Architect shouldn't be concerned with the operational monitoring of the environment once it becomes operational any more than a Buildings Architect is interested in the procedures that should be followed to maintain a building once it has been built.

Everything else has its place but it is the designers that govern implementation, operations manager that governs running the applications and the accountants that control the financing of the application.

The Enterprise Architect may want to influence these areas but they are not a core activity of the architectural function.

Given that, in the next couple of articles we are going to focus on defining the minimum requirements for an Architectural Framework.

As many, many other people have previously noted, IT Architecture is predominantly a collection of rules and patterns that the architect has applied to solve a particular problem. This is the real Architectural Framework and at the highest level covers::
- The Architectural Principles that define what must be true (or what is assumed must be true) at the boundaries between different components of the domain.
- The Architectural Patterns that describe re-usable concepts underpinning significant parts of the architecture.
- The Architectural Component Parts that describe how the domain is divided into sub-domains to reflect the business activities and, if we’re lucky, make it manageable.

A key point about a Framework is that it should avoid making any mention of systems or applications that currently exist within the enterprise - its main purpose is to provide something that the operational environment can be compared against once it is built.

The Architectural Framework is too large a subject area to be covered in a single article so this instalment covers the first item on the list – Architectural Principles - and explains their purpose within an objective Architectural Framework and an explanation of the underlying principles for defining them.


The Framework defines how we manage the Architecture itself i.e. think about irt as Architecture for Architecture. 
It defines the patterns, processes, principles and practices that we use to create and manage the architecture itself.

It's tempting to call this a Meta-Architecture (in the same way we refer to Metadata as Data about Data)