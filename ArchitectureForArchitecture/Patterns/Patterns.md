---
title: Patterns 
parent: Architecture For Architecture
layout: default
nav_order: 4
---
#   Patterns

##  What Are Patterns?

The term "Pattern" is usually attributed to Christopher Alexander who, in his co-authored book "A Pattern Language: Towns, Buildings, Constructioni", described the concept of having collections of "patterns", forming a Pattern Language, which can then be combined according to certain rules to provide solutions to larger and more complex problems.
In Information Technology the seminal book on patterns is generally regarded as Design Patterns: Elements of Reusable Object-Oriented Softwareii” which in turn spawned many patterns books covering other areas of IT not to mention many thousands of web-sites on the subject.
However, as that book testifies, pattern-based analysis have been around for thousands of years and defining patterns is the predominant approach taken to capturing essential knowledge in every area of intellectual activity. All knowledge and activity has an underlying pattern. Understanding “Everything” (big “E”, as in “Life, the Universe and Everything”) is about discovering and formulating patterns!
The intent of a Pattern is simply to capture the essence of a solution in a form that can be easily communicated to those who need the knowledge and present the information in a coherent and accessible form reduces the potential for misunderstanding.
A Pattern is any type of model, template, algorithm, equation or artefact that describes a problem and how it may be solved. It can take many different forms ranging from very precise algorithms, such as mathematical equations, that exactly describe a comprehensive solution to a well defined problem through to very abstract patterns describing nebulous concepts such as macro-economic behaviour.

For example, this is a Pattern (an Equation expressed using Algebraic Notation) for calculating the hypotenuse of a right angled triangle:

![Equation Example Pattern](EquationExamplePattern.png)

This is a partial pattern (part of a Template expressed in the EBNF notation) for constructing a Book:

    Book ::= Title [ Contents ] Chapter { Chapter } [Appendices]
    Chapter ::= [ Number Title | Number | Title ] Paragraph { Paragraph }
    Paragraph ::= ...and so on

This is also pattern (a Data Domain expressed as a Concept Map) showing the organisation of information present in a particular knowledge domain:

![Concept Map Example Pattern](ConceptMapExample.png)

This is also a partial Pattern (part of a Model expressed in the Martin Entity-Relationship Notation) showing the construction of a Powered Vehicle:

![Entity Relationship Example Pattern](EntityRElationshipExample.png)

Finally, this is also a Pattern (an Algorithm expressed using a UML Collaboration Diagram) describing the interactions in a message-based Authentication process:

![Collaboration Diagram Example Pattern](CollaborationDiagramPattern.png)

All these patterns appear to be radically different, which illustrates the scope that patterns can take, but when analysed they all have the same basic characteristics, namely:
- The Patterns are both abstract and concrete at the same time. They are Abstract in the sense that they describe a generic solution to a generic problem in generic terms but Concrete in that they can be directly applied to a particular instance of a problem to construct a definite solution.
- They are expressed in a formal Pattern Language tailored to the domain that the Pattern applies to.
- Once created they are reusable and can be applied many times to other problems of a similar nature. Even if not directly applicable a Pattern can still indicate the general shape of any derived pattern e.g. the “Powered Vehicle” indicates the general structure of a Car, Lorry, Aeroplane, Train etc but may need extending or modifying to deal with the specifics of each.

A couple of the examples may even be considered to be Models in the traditional IT sense of the word. They are!

The main difference between a Model and a Pattern is the purpose for which it was created. A Pattern purports to be a general solution to all problems of a particular type whereas a Model only purports to be the solution to an individual instance of the problem.

It could even be argued, though it would be an entire article in its own right, that a Pattern is actually the Meta-Model for a Model. Consequently from the perspective of an individual Problem both Pattern and Model can be used interchangeably to label the artefacts required to explain the Solution to its Sponsors and Implementers.

Another important point to make is that Patterns are not Principles!

A Pattern suggests a general approach to a solution but, unlike a Principle, is not an absolute constraint – there may be other patterns that are equally applicable that may produce the same solution with different techniques.

Architectural Patterns are the beginning of the actual Architecture where the Business Requirements and the Architectural Principles and, if we’re being realistic, the existing Architecture are brought together and potential solutions identified and incorporated into the Framework.

For any given Architectural Principle there may be many different Architectural Patterns that could be used. For example, we may decide upon a Request / Response Service-Oriented Environment then there are nine distinct interaction patterns that could be applied to the problem each with different capabilities, benefits and disadvantages.

Equally we may decide to have a “Single Version of the Truth” with a single “Database of Record” for each “Data-Item of Record” but does this mean that we have the “Single Centralised Database” or the “Distributed Federated Database” pattern? Either could apply depending on the overall Business Requirements and future Business Plans.

In this article we are going to discuss what Architectural Patterns are and how they fit into the Architectural Framework.

## A Note on Selecting a Pattern Language

There’s no such thing as a perfect Pattern or Modelling Language which meets all the requirements that an architect may have to address or can express all the concepts they may want to communicate to someone else.

In IT, perhaps more than any other area of activity, there are literally thousands of possible Pattern & Modelling Languages that could be used to define and communicate any aspect of the Architecture to its audience.

There are dozens of different notations available for producing a Data Model e.g. UML, Chen E-R, Martin E-R, Express-G, ORM, OMT and just as many for describing Data Flows e.g. UML, Gane-Sarson, Warnier, DSSD, DFD and there are literally thousands of languages available for describing Business Processes though most of them we call Programming Languages (many a person has observed that the program code is just a model of what the computer is supposed to do – the generated machine instructions are the real programs).

All of these Modelling Languages have built in assumptions about how something will be implemented which in turn limits how something can be expressed used that Pattern Language.

For example UML assumes that the deployed system will be an object-oriented software environment and that everything will be identified by an “Object ID” (usually a memory pointer). However in a Business Information Model where “identity” is externally defined by the Business Stakeholders data intensive environment - assuming that everything has a system generated “object ID” just doesn’t work when talking to people about the real-world data. Equally the UML notation suffers some significant limitations when using the business language to label the terms used to identify data-items.  

If we look at the examples in the opening section we can hopefully see that expressing the equation for calculating the hypotenuse would be almost impossible to communicate clearly using an Entity-Relationship diagram or a Concept Map and equally the Construction of a Powered Vehicle couldn’t be easily communicated using the EBNF or Algebraic notations.

Consequently, it should be easy to conclude that choosing the appropriate Pattern Language to fit the target Architecture is an important choice and, similarly, once a Pattern Language has been chosen then it must be consistently applied across the Architecture to ensure there is no confusion over what is being communicated.

In a complex environment it might even be the case that more than one Pattern Language will be required to express all of the viewpoints required to communicate fully.

Even if a widely acceptable Pattern Language is selected it may still be necessary to further constrain the selected language to fit the specific business domain.

## Characteristics of Appropriate Architectural Patterns

Architectural Patterns are the “Engineering” part of Architecture. They allow the problem domain that has been decomposed into a discrete set of characteristics (the Business Requirements) to be solved using previously defined and tested generic solutions.

Choosing Architectural Patterns is one of the areas where the potential benefits of the activity can save a disproportionate amount of time and provide a Return on Investment that far exceeds the initial cost spent identifying the appropriate patterns from the almost unlimited number available.

Unfortunately identifying and choosing Architectural Patterns can be a bit problematic because there are so many of them with new ones emerging every day and, just as important, we have to be sure that what is selected is genuinely an Architectural Pattern and not one of the lower-level Design or Implementation Patterns.

Hence we need to consider the characteristics that a good Architectural Pattern should have and how to differentiate them from a Design or Implementation Pattern. The important characteristics are:
- Solution Focussed
- Platform Independent
- Flexible
- Diagrammatic
The following sections discuss these characteristics in more detail.

### Solution-Focussed

Enterprise Architecture is nearly always seen as an “ivory-tower” activity and there is always resistance from development teams to taking advice from people who are not directly involved with the implementation of the application.

This is not just a downwards problem, sometimes people up the management chain have the same problem in that they need to see how a particular Pattern directly applies to their area of interest otherwise it is seen as just an intellectual exercise.

If either party doesn't "get it" then the pattern will probably be ignored and fail in its intent.

The Architectural Principles and Business Requirements define the restrictions that everyone will be working under and the Architectural Patterns should focus on enabling something to be done and shaping the boundaries of the solution.

A good pattern is one that clearly shows its applicability to meet one or more of the business requirements and also clearly describes to the implementers how the pattern assists in deployment of the solution but does not dictate how it will be deployed.

### Flexible

The best patterns solve more than one of the current problems and can be adapted to solve other, as yet unforeseen, problems as they arise.

Unfortunately, Flexibility has the risk of introducing complexity. If we return to the equation for calculating the Hypotenuse, which was:

![EquationExamplePattern.png](EquationExamplePattern.png)

This equation covers all of the stated cases but can be considered inflexible because it only applies to Right-Angled Triangles. A more generic solution to calculate the length of the line opposite a known angle in any Triangle is:

![Enhanced Equation Example Pattern](EnhancedEquationExamplePattern.png)

However it may be more flexible but the equation is also more complicated because we’ve introduced the concept of Cosine which now needs defining and the need to know one of the internal angles because we’re no longer sure that it’s a right-angle.

In the long-term the second formulae is a much more useful pattern to have available. Whether the additional flexibility and complexity are useful or not will depend purely on the Business Requirements and the number of required scenarios that the simpler pattern solves compared to the number of scenarios that the more complicated pattern solves.

The same principle applies to all Patterns – sometimes the introduction of a little extra complexity produces a far more useful Pattern that was originally conceived.

### Platform Independent

>    Note:
>    To clarify up-front a general point of contention in most arguments about independence but Platform Independent does not mean Technology Independent!
>    Technology is the general collection of hardware and tools that could be used to carry out an operation whereas a Platform generally describes the specific tools to be used. A DBMS is a Technology tool but Oracle, DB2 and SQL Server are DBMS Platforms. Similarly Object-Orientation can be regarded as a Technology but Java, C++ and .NET are Development Platforms.
>    The distinction is not always easy to make and no doubt not everyone will agree with the distinction that I’ve made but I believe it’s important to separate the two.
>    Architectural Patterns should be about “What the solution is” not “How the solution is implemented”.

Two maxims that I believe should always be borne in mind when establishing Platform Independence are:

    “Your Data Will Always Outlive Your Applications”
    “The Business Stakeholder Couldn’t Give A Hoot About the Implementation”

The business of Business is to provide a service to its customers, make profits (even charities should be increasing their working capital year-on-year to allow for future activities) and meet its regulatory obligations. In nearly all business cases IT supports this by moving information around the company and delivering it to people (or computers operating as proxy people) to act upon then storing it away somewhere safe so that it can be examined again later. IT is simply an enabler of the business activities but is never the reason for an activity to exist.

Consequently any Architectural Pattern that forces a particular operating environment to be used is not Platform Independent so should not form part of the architecture. If platform specific features appear to be essential then either the Business Requirements are incorrectly stated or the Architectural Pattern is not correctly defined to an appropriate level of abstraction.

Platform Independence isn’t always easy to identify because often the Pattern Language is the same as the Design Language and sometimes the same Implementation Language so the differences aren’t always easy to spot. For example the following Pattern (created in Altova XML-Spy) describes the general structure of a Service Response Message:

![Service Message Example Pattern](ServiceMessageExamplePattern.png)

We could interpret this as being a specific XML Message (in which case it’s an Implementation Model) but it’s actually establishing the general characteristics of a Service Response Message but doesn’t provide any detail about how each development team must implement it (i.e. it’s defined using XML Schema but could be implemented using DTD) and, in particular, the Content is left completely undefined.
In most cases Platform Independence can be achieved just by removing Platform Specific terms and replacing them with generic terms to identify a concept. If the Pattern still makes sense and can be migrated into other problem areas then there is a high probability that it is genuinely an Architectural Pattern rather than a Design or Implementation Pattern.

### Diagrammatic

This may appear to be a subjective observation but there are many, many research papers published in the area of Human Learning that conclude that the human mind is predominantly a visual processor and that people gather and process more information by sight than through all the other senses put together.

The adage that “A picture is worth a thousand words” is very true and should be leveraged wherever possible.

Many parts of the Architectural Framework are generally better represented using diagrams rather than being described in words. For example expressing the following quite simple diagram on Coherence Boundaries solely in words would be tedious and difficult:

![Coherence Boundary Example](CoherenceBoundaryExample.png)

Words, as shown in the diagram, should be reserved for highlighting interesting points and providing definition of terms.

Obviously there is more explanation required and there are a number of terms that need to be defined (so would be included in the Glossary discussed in Part 2) but as part of an Architectural Pattern a diagram is much better than a purely textual explanation.

However a diagram is only meaningful if it communicates successfully so, because at the architectural level we are generally dealing with high-level concepts, any diagrammatic notation should utilise the minimum number of representative symbols to describe different things of interest and the minimum of detail required to convey the message.

## The Key Architectural Views

Most of the time when we talk about Patterns we are usually discussing individual components and features of the overall Architecture (Micro-Patterns) but there are also patterns that can apply to the entire Enterprise Architecture as well (Macro-Patternsiv).

All of the recognised Architectural Frameworks (Zachman, TOGAF, IE etc) are Macro-Patterns in the most generic sense because they describe an approach to solving the problem of managing the full lifecycle of an Enterprise’s IT.

To make the architecture-description content effective and well-accepted, we must identify the scope of our architecture coverage and the intended audience, so that we can provide the right material to meet peoples' interests and backgrounds.

The standard Architectural Frameworks suggest doing this by presenting different “views” of the architecture. All of them define a different set of views, or maybe the same view with a different label, and there are four core views that are consistently described which are:
- The Functional Business or Domain View representing all the business processes and activities that must be supported.
- The Information or Data View representing the data that is required by the business to support its activities.
- The Integration or Data-Flow View representing the flow of information through the business, where it comes from and where it needs to go.
- The Deployment or Technology View representing the physical configuration and technology components used to deploy the Architecture in the operating environment.

Although the final “to-be” architecture would provide a business specific description of each of these views the Architectural Framework should satisfy itself with providing patterns underpinning the final architecture once it is formulated.

In the following sections we look at what forms an Architectural Pattern might take in each of these views.

### Functional Business Area or Domain View

This is an area where few patterns already exist or have been documented and most Business Analysts generally start all of their analysis from scratch with a blank sheet of paper and no pre-conceived ideas of what a given process should look like within an organisation.

However Patterns do exist and could be re-used if we took the time to recognise them.

Back in my early days I cut my teeth designing and developing Accounting systems (we didn’t do architecture in those days) covering all the major business administration functions e.g. sales, purchasing, payroll, asset management, financial reporting etc.

Last year as part of an engagement with a Financial Investment company I was asked to analyse the investment trading and portfolio management processes. Nearly every activity in the process had a direct analogy with the activities identified during my accounting days. In many cases the activities even had the same labels.

From an Architecture perspective it is the similarities rather than the differences in these apparently disparate processes that are important. All organisations undertaking a similar business activity will probably have similar high-level business processes that will only differ at the detailed level.

Any manufacturing company will create a production to systematically build the product and at various points in that process particular components will need to be available. A Publishing House will have its own processes that are different to the Manufacturing processes but similar to all other Publishing Houses.

This is why an organisation tends to hire people from the same Business Sector or with a given professional background because they recognise at the corporate level that experience is transportable between organisations.

It is therefore logical to deduce that there are patterns of activity that can be applied to the Functional Business Area and these should be identified.

### Information or Data View

Many people, including myself, would argue that Information or Data Architecture is the only true form of Enterprise Architecture simply because it is the use and distribution of information that makes a business run smoothly. It's also the case that most business users understand their data far better than they understand the software that will process it.

It is for this reason that some sort of high-level model of the information within the enterprise is important. Unfortunately most data-models dive straight in at the granular level and provide far too much detail to be able to communicate concepts effectively.

A common misconception when producing a Business Information Model is that it has to be detailed in order to be useful. This isn’t true! At the architectural level the Information Model just has to be explicit enough to explain what types of information is available and how it is organised.

Instead of a detailed data model an Information View is required that represents the higher level Business Concepts and how they are associated with each other.

Returning to the diagram presented as an example in the opening section, which was:

![Concept Map Example](ConceptMapExample.png)

From an Information View perspective this provides all the information necessary to understand the content of this particular data domain. It describes all the main groupings of data (the data domains), the major entities within those groupings and the main associations between those entities.

It does not contain so much detail that the basic concepts are lost and provides just enough information to show the integration points where new data-sets would probably be incorporated if and when they are introduced.

### The Data Integration or Data-Flow View

Data Integration is an area that has an extensive number of Patterns already defined probably because it is the area that most technology vendors focus on to sell their products. Unfortunately many of those patterns are published as Deployment Models to accentuate the product being marketed but with a bit of thought could easily be adapted into Macro-Patterns.

At the micro level a data-flow simply involves two parties, either of which can be man or machine, and the transfer of information between them. There are an almost infinite numbers of ways that a collection of parties or data-flows could be combined together (theoretically the limit is a Factorial of a Cartesian join of the number of parties involved) but in reality for any given business activity there are a small number of optimal, or nearly optimal, patterns for minimising the data-flows to efficiently complete the activity.

For example the following diagram represents the data-flow for a large business intelligence and marketing data warehouse that I recently drafted the business proposal for:

![Data Integration Example Pattern](DataIntegrationExamplePattern.png)

This is a pretty generic Data Integration pattern that could be utilised for a marketing company or a research company or be used by a government department responsible for formulating and monitoring policy. For a specific industry decisions will need to be made to identify who constitutes each category of user, how each of the identified data-sets will actually be deployed and exactly what data they contain but the pattern itself is re-usable.

The following diagram (first seen in Part 1) is also a Pattern for a Data Integration View that represents a significantly different environment:

Like the previous diagram it covers all the main locations that data may be present and how it flows between those locations. The main difference is that this is a highly distributed environment involving a large number of different organisations. This isn’t apparent from the diagram (nor should it be) because once the interfaces between each component are established and well-defined the actual physical deployment should not be a concern at this level.

With a bit of squinting and generalisation of the terms the same approach could be applied to any report production, registration and storage environment. In fact in the last 2 years exactly the same overview has been used on four separate projectsv and I’m about to use it for at least one more project this year.

So, to conclude, Macro-Patterns exist for the Data Integration View and are re-usable once they are identified.

### The Deployment or Technology View

There are also a significant number of existing patterns in this area but with the vast array of technology available I don’t believe that there is much benefit in trying to document characteristics of an individual piece of technology.

Instead the other three Architecture Views and the Business Requirements should identify the characteristics of each Technological Component and then we find some Technology that fills the gap.

In many cases much of the technology will already be established in an organisation and in-house expertise will be available to ensure it fits the Architecture. Where the technology isn’t already on-site then most solution vendors will happily try to show you how their products will meet your requirements.

## Documenting “New” Patterns

Information Technology in all its forms is a continually evolving activity and patterns, processes and solutions are constantly being discovered mostly at a faster rate than any of us can possibly absorb.

On the other hand, there’s rarely anything new and most “discoveries” are just refinements of what came before. The only reason we keep discovering new ways of doing things in IT is usually because we haven’t bothered to fully document the underlying patterns for the previous way we did things and hence don’t realise that the “new” way was the “old” way all along.

Unlike many other academic areas, there is not a single repository available to IT Architects that we can go to as a resource for researching Architectural Patterns and proposing new ones that we think we have discovered. IT is an innovative and creative industry and over the years I have seen some absolutely stunning solutions to business problems that could have been applied to many other business areas in addition to the initial deployment but never made it into the Patterns arena.

On a personal note, this is an area of IT that could be significantly improved.

There are many reasons for why new patterns aren’t always published but until this is improved I don’t believe that IT will be regarded as a mature profession this in the same way as Law, Accountancy and Medicine (to name but three) are regarded as Professions.

We could of course just leave it to the “industry heavyweights” to do all the thinking and identify the patterns and document their findings but that means that the rest of us miss out on all the fun parts of creative thinking in IT.

Personally I frequently find “new” patterns and join dots between subject areas that I previously thought were isolated. It may not always be original thought (I’m not arrogant enough to think I’m really the first person to think of something) and someone else may have got there first many years before me but if I’ve never seen the pattern before or heard any mention of it then it should be considered “new” and dealt with accordingly.

There are many on-line resources that describe the sort of things that a well defined Pattern should include. My personal choice, because it focuses on the pedagogical aspect of Patterns, is the approach described in "Documenting Good Education & Training Practices Through Design Patterns" (Mitchell Weisburgh – see link) in which is proposed nine potential aspects to building a pattern.

The approach is aimed at defining a scenario for a particular pattern that looks something like this:

>    If I find myself in some [Scenario] like [Examples], and I face this [Problem], with these [Constraints], but my situation is different from these [Related Patterns]. Then I should think like this [Rationale] and if I want this [Resulting Context] then I should follow this [Pattern]. And here is a [Name] to help me remember this scenario.

Each of the elements in brackets represents a characteristic of the Pattern that may need to be described although not all characteristics need to be described for all patterns.

“New” Patterns must be treated with more care that “existing” patterns because of the absence of a body of work to build a consensus against. Applying an approach like the one described above should provide a systematic analysis of a “new” pattern to decide whether it is robust enough to be used as part of an Architectural Framework.
