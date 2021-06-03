# Design Doc 002 Benefit Eligibility

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: [Names of who Authored this Design Doc]

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview  

High level summary describing what this design doc entails. Should inform the reader whether its useful for them or not... 3 paragraphs max


## Context

Related story: [Eligibility Filters](https://bf-decd.atlassian.net/browse/BF-115?atlOrigin=eyJpIjoiYjM1YWU2NWM2N2JkNDNkZjg0ZGJjNzA3Yjk5MjFkODIiLCJwIjoiaiJ9)

Benefit Finder is intended to have many benefits with a need to prioritise by relevance for the end user. The concept is when a user selects a value for their situation using the drawer component, that the input can be filtered through a set of eligibility criteria related to benefits returning a relevance score. The relevance score will then be used to order the benefits by most likely eligible and grey out benefits deemed not eligible. Since we can't guarantee accurate results all benefits will still be displayed with their eligibility criteria showing why it did or did not pass.

## Goals and Non-Goals 

### Goals 

* Benefits have a prioritisation based on eligibility criteria
* Eligibility criteria will be returned with passed/failed/unknown
* Eligibility criteria to remain at a high level

### Non-Goals 

* Benefit content will not be included
* Implementation of all possible eligibility criteria (the tool should be a generalist for potential benefit matches)


## Milestones 

What are the high level checkpoints and when do we want to achieve them 

`Start Date: [ some date ]`

```
Milestone 1 - [ goal ] [date]
Milestone 2 - [ goal ] [date]
.
.
.
```

`End Date: [ some date ]`

## Existing Solution 

If there is an existing solution what is it, why does it need to be changed ( maybe illustrate problems through a diagram ) ... link to the old design doc if necessary 

## Proposed Solution 

Technical Architecture section... describe in technical details the new solution and how it will solve the outline problems. Be detailed here... diagrams are always an asset. A developer should be able to read this section and understand what they need to do while you not being there

## Testability, Monitoring and Alerting 

How will this solution be tested, once in production how will things be supported and how alerts will be sent out when things go wrong

## Additional Impacts
 
examples:
* Will this require an increase resources ( Devs, DevOps ect )
* Any security implications ? 
* Does this need to be communicated in any way to effected stakeholders ? 


## Open Questions 

Any open questions that can't be currently addressed


 