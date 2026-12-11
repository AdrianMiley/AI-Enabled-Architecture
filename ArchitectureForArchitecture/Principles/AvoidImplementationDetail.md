---
title: Avoid Mere Implementation Detail
parent: Principles
layout: default
nav_order: 99
---
#   Avoid Mere Implementation Detail

This is a term I use a lot to mean “irrelevant information at a level of detail below this one”.

In terms of carrying out or implementing any operation there is always a level of detail that may be important lower down but can be ignored at the level of abstraction under discussion.

This is true no matter what the subject area is or what level of detail is currently being discussed.

For example, I don’t need to know how a DVD Player is works in order to utilise it – I just need to know that it can be built. In order to build the DVD Player I don’t really care how Electricity works at the sub-atomic level – just that it does.

Equally, when producing a software design I shouldn’t need to know what language will be used to write the code. Recursively, at the code level when I issue “file open” and “file close” instructions (for example) I don’t care how the operating system actually opens and closes files. I just care that it can do so and what goes on underneath the bonnet is Mere Implementation Detail from the code writing perspective.

Stripping out Mere Implementation Detail generally makes most things much easier to understand. 
