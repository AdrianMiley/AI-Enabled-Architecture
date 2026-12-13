---
title: Design Principles
parent: Designing An Architectural Framework 
layout: default
nav_order: 3
---
#   Design Principles

I'm a big fan of Iterative Development ([Wikipedia](https://en.wikipedia.org/wiki/Iterative_and_incremental_development)) in the belief that long-running projects will be subject to many changes during their lifecycle so not conducive to "**Big Design Up-Front**" ([Wikipedia](https://en.wikipedia.org/wiki/Big_design_up_front)).

In normal Application Development the Objectives or Requirements define the capability that we're trying to deliver and the success criteria that indicate when we're achieved those objectives (and we'll state those when we need to).
Objectives are generally quite concrete and measurable.
With Objectives or Requirements we can state what is required in a very specific way e.g. "Implement a new feature that allows users to do X" and we can clearly test whether that has been achieved or not.

In addition to concrete functional objectives there are also an additional set of characteristics that we are trying to achieve that are non-functional (i.e. do not state what the system behaviour is) but are just as important to establishing success.
These are what I'm referring to as **Design Principles** (sometimes called **Non-Functional Requirements** but I really dislike that term) because they define general characteristics that we are looking for in any solution so matter what problem the solution is trying to solve.

Design Principles also tend to be a bit more abstract that Objectives or Requirements and hence are not so easy to define in a concrete way.
They tend to include words like "maintainable", "scalable", "reproducible", "sustainable" and testing whether those things have been achieved is not a true or false outcome.
They also tend to be difficult to measure

Finally, we tend not to think about principles in the context of defining a Socio-Economic Framework such as the Post Work Society (or at least nobody has done so in any of the publications I've read on this subject) but I've always found them useful.

Hence I included this section because I believe that desired Design Principles are not stated (and agreed upon) up-front then eventually the system being developed will deteriorate into chaos because different parts get built to a different set of underlying principles and eventually inconsistency breaks the system.

##  What Does Good Look Like?

Back in the days when I did a lot of consultancy one of the up-front questions I asked was "_What does good look like?_" (and, equally, "_What do we think is bad?_") irrespective of what any potential solution might be.
This is quite a fundamental question because there's no point in proposing any solution that is unsustainable over time or is not scalable or that it is not reproducible or that it is not maintainable.

Essentially, finding out that something is not fit for purpose after a lot of time and effort has been expended on a solution is a very expensive way to find out.

So Design Principles serve a secondary purpose of contributing to the definition of success.

Defining what good looks like also leads into answering the question "_What are we optimizing for?_" because once we have a set of principles we also have a set of things that need to be balanced against each other and potentially resulting in trade-offs.
When that happens we need to be able to make decisions about what is more important and what is less important and hence what we are optimizing for.

Plus, if we change the relative priority of a Design Principle then it inevitably will have a knock-on effect on the rest of the system and need to be carefully considered before changing them.
In an extreme case what was previously a "good" solution might inadvertently become a "bad" solution. 

This can only be done if they are clearly stated and agreed upon up-front.

##   Principles vs Requirements

| Feature      | Design Principles 🎨                                   | Business Requirements 💼                         |
|--------------|--------------------------------------------------------|--------------------------------------------------|
| Core Focus   | User experience, usability, and product feel.          | Business value, revenue, and operations.         |
| Answers...   | How should the solution behave?                        | What does the business need to achieve?          |
| Driven by... | Human psychology, empathy, and design standards.       | Market demands, profit goals, and legal rules.   |
| Example      | "Interfaces must load instantly and feel lightweight." | "The app must process payments via credit card." |

##  The Fundamental Principle

Given my stated Iterative Development background the single most fundamental principle is...

    The only sign of success is a working solution that is being used by real people in the real world.

Unfortunately, this Fundamental Principle itself raises a problem because this is speculative work and we don't have a real solution to test against so we can't know if the solution is actually working or not.

