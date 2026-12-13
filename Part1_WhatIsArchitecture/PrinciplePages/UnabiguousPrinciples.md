---
title: Principles Are Unambiguous 
parent: What Are Principles?
layout: default
nav_order: 4
---
# Unambiguous Principles

An Architectural Principle is to all intents and purposes a rule stipulating a design constraint that has been applied to the proposed architecture and must be true for all artefacts within the architecture.

A memo generally referred to in many industry standards as RFC-2119 "Key words to Indicate Requirement Levels" (see http://www.faqs.org/rfcs/rfc2119.html by Scott Bradner, March-1997,) defines a number of keywords that should be used to categorise requirements, assertions and rules. The (slightly edited) core of the memo defines the following:

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY" … in this document are to be interpreted as…

1.	MUST - This word mean that the definition is an absolute requirement of the specification.
2.	MUST NOT - This phrase means that the definition is an absolute prohibition of the specification.
3.	SHOULD - This word means that there may exist valid reasons in particular circumstances to ignore a particular item.
4.	SHOULD NOT - This phrase means that there may exist valid reasons in particular circumstances when the particular behavior is acceptable or even useful.
5.	MAY - This word means that an item is truly optional. An implementation which does not include a particular option MUST be prepared to interoperate with another implementation which does include the option. In the same vein an implementation which does include a particular option MUST be prepared to interoperate with another implementation which does not include the option.

These were originally intended to provide definitions for writing Technical Standards and work very well in that area but don’t cover the whole story when defining Architectural Principles.

When stating an Architectural Principle the word "MAY" should never appear because it indicates something that is optional. It is therefore a Design Guideline and the designer will decide whether it will be implemented or not.
SHOULD and SHOULD NOT are a little more complex because, as stated in RFC-2119, they also appear to indicate conditions that a designer can subsequently ignore and decide not to adhere to the requirements of the statement if they feel they have a good case not to.

However SHOULD logically translates into "MUST … EXCEPT WHERE…" and SHOULD NOT translates into "MUST NOT … EXCEPT WHERE …". In both cases we have an absolute MUST statement coupled with a set of documented "exceptions to the rule". It is the exceptions that are important here and as they are identified must be incorporated into the rule and hence becomes part of the rule.

The absence of the EXCEPT WHERE clause doesn't mean that the Principle must be blindly applied everywhere but does mean that, at the time of drafting the Architectural Principle, there are no known exceptions… but one can always be defined later if and when one is identified.

Each architectural principle therefore translates into a Boolean assertion that is either true or false when applied to the design proposals and deployment plans.
That certainly meets our "unambiguous" criteria.

Given the above we can conclude that things that MUST be true are objective Architectural Principles because the do not give the Designer any flexibility in approach whereas things that MAY be true are just subjective Design Guidelines.

