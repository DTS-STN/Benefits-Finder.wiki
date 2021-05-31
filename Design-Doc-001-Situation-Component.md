# [ Situation Design Document ]

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: Benoit Cloutier

Reviewers: TBD

## Overview  

This design document is to inform the reader how to use the Situation component on Benefit Finder. It will also help developers understand how to add sub-components into the Situation component.

## Context

Benefit Finder is an application to help users find Canadian benefits as quickly as possible with the less amount of questions asked to the users. To evaluate eligibility, a minimum of questions must be asked. This is where the Situation component comes in. this component will be filled with simple questions like your province, your age, your average salary, and more. 

As the questions are answered (values are entered in the fields), the list of benefits on the same page will dynamically filter/reorder, detecting eligibility. 

## Goals and Non-Goals 

### Goals 

* describe the desired user impacts of the solution and what you want it to achieve from different user perspectives
* describe how you will measure success

### Non-Goals 

* describe what this solution is not trying to achieve and what will not be fixed or implemented by this solution 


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


 