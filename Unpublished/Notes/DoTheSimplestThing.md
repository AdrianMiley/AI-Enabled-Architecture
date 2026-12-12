---
title: Untitled
parent: Unpublished
---
“Do The Simplest Thing That Could Possibly Work” is a concept pushed by the Extreme Programming and Agile Development communities.

Note:	When they hear or say “Do The Simplest Thing That Could Possibly Work”, a lot of people really mean:

>    Take the simplest approach you can think of for solving the immediate problem, paying no attention to how a simple solution to the immediate problem might affect the overall complexity of the surrounding context.

This thought is an absolute disaster from an architecture perspective because obviously we don’t want to have to redraft the architecture every time the Business Requirements change
I.e. it references a greedy heuristic for creating a plan by taking a bunch of 'simple steps', despite the fact that all those simple steps might ultimately form a path that is considerably more complex and potentially far less efficient than doing a bit of BigDesignUpFront and either scaling the daunting walls or blasting straight through the mountain.

This is often combined with refactoring to some good effect, as abstractions and simplifications arise from the morass of greedily written code. However, the 'SimplestThingThatCouldPossiblyWork' almost never involves writing a BoostLibrary or inventing and implementing a DataModel or creating an entirely new programming language before you start on the core of your project, no matter how much simpler your overall project (including the associated complexities of the pre-implementation labor) becomes after having implemented it.

From an architectural perspective, “Do The Simplest Thing That Could Possibly Work” really means

- Have the fewest number of Architectural Principles than you need to achieve the standard you want.
- Have the smallest number of simple components you need to explain to the business where everything goes and where each

From a Project Management perspective, it is far easier to parallelize than is Big Upfront Architecture if we can break the plan down into small sets of discrete “simple things” and, by only solving the immediate problems, you’ll always end up with a system that is
Giants with big thoughts and bigger designs tend to be singular, slow entities that often can and are willing to take years to get everything right. One cannot allow programmers to wait on these behemoths, no matter how world-shaking their creations may become.

We're saying more than that, or less. We're saying consider all solutions to your task that could possibly work. Implement the simplest solution. Refactor from there if and when needed. We're saying that if you build your objects properly you won't ever paint yourself into a corner. And we're saying that when you do enhance the simple solution (and you generally will), you will always wind up with a system that is just right for what it does so far. And we're saying that that is just where you want to be. Everything just right, nothing added that isn't needed. -- RonJeffries

Moreover, the cost of recovery from painting yourself into a corner is arguably (much!) less than the cost of big up-front design which tries to cover lots of contingencies. It depends on the corner, but I bet it'll take less time to recover from an average corner than it'll take to complete an average big up-front design. Obviously, average is a very loaded word in this context. -- BrentNewhall

I have found the opposite to be the case. I have found that I am much more likely to paint myself into a corner when I try to do an expansive design. It is far easier to add something to a simple design, when needed, than having to tear apart an extensive design that is not quite right. Too many times, what looks right on paper now has obvious problems when someone tries to use it a year later.

The simplest thing that will work is almost certainly not the first thing that will work.

Often a number of attempts will be made to get a fully working solution taking the “scientific approach” of 

    “Hypothesise  Test  Analyse Results  Refine”. 

However that doesn’t mean that earlier iterations prior to the final solution are unusable!

The 80:20 rule – first 80% functionality takes 20% of the overall effort – certainly should apply here

If we’ve defined our architecture in terms of the moving components that need to exist and the capability that each component needs to provide, ignoring the technology used to realise each component, then we have provided the Development Team the flexibility they require to experiment with different solutions to the problem. It is then up to them, possibly over multiple iterations of the component, to find “The Simplest Thing That Will Work” through refinement.

As long as they have followed the blueprint and the component supplies all the desired capabilities then we don’t care how they did it or how the 
