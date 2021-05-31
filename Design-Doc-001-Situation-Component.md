# Situation Design Document

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: Benoit Cloutier

Reviewers: TBD

## Overview  

This design document is to inform the reader how to use the Situation component on Benefit Finder. It will also help developers understand how to add sub-components into the Situation component.


Note: For developers, situation component is also called Drawer component in the code.

## Context

Benefit Finder is an application to help users find Canadian benefits as quickly as possible with the less amount of questions asked to the users. To evaluate eligibility, a minimum of questions must be asked. This is where the Situation component comes in. this component will be filled with simple questions like your province, your age, your average salary, and more. 

As the questions are answered (values are entered in the fields), the list of benefits on the same page will dynamically filter/reorder, detecting eligibility.

For developers, the situation component, situated in index.js, is called Drawer.js because it acts as a drawer on mobile. Every question in the drawer is warped with a component called DrawerItem.js to keep the style organised. So to add a new drawer item or question in the drawer, wrap whatever is added in between a DrawerItem component inside the Drawer component like this:
```<Drawer>```
  ```<DrawerItem>```
    ```// New item/question/component goes here```
  ```</DrawerItem>```
```</Drawer>```

## Goals and Non-Goals 

### Goals 

The goal of this component is to help refine the eligibility evaluation for each user. In other words, the goal is to personalise the list of benefits depending on the user's criteria. The list of benefits should be ordered by priority of eligibility. For example, if a user enters an age of 18, the Old Age Security benefit would be at the bottom of the page, disabled. On the other hand, if a user enters an age of 65, the Old Age Security would be at the top of the page, enabled.

Defining this being successful is when the correct benefits are displayed depending on the criteria entered in the Situation Component. In addition, the benefits that the user is not eligible for are placed at the bottom of the list, greyed out. The reason why the benefits are never hidden is because the user might want to see what the benefit is and why they are not eligible.

### Non-Goals 

In terms of non-goals, it is important to understand that Benefits Finder is trying to bring users as close as possible to the benefits they are eligible for. However, Benefits Finder is not 100% accurate and can sometimes not know the eligibility status for the user. Thus, the situation component should not be relied on to find all benefits applicable for the user. It is simply made to bring each user closer to their eligible benefits depending on their criteria.


## Milestones 

User Story: https://bf-decd.atlassian.net/browse/BF-102

`Start Date: May 14th, 2021`

```
Milestone 1 - **Drawer Component Mobile**, Container to store every questions in Mobile view. May 19th, 2021.
Milestone 2 - **Drawer Component Desktop**, Container to store every questions in Desktop view. May 20th, 2021.
Milestone 3 - **DrawerItem Component**, Style all items in the Drawer component. May 20th, 2021.
Milestone 4 - **Move Situation in Drawer**, Placed all questions in the Drawer component. May 21st, 2021.
```

`End Date: May 21st, 2021`

## Existing Solution 

Since Benefits Finder is new, the Situation component is also new. However, it is being paired with an already existing asset called "Filter by Life Bundle". This existing component orders the benefit list by groups called Life Bundles, think of it as categories. The Situation component refines the ordering with the entered values.

## Proposed Solution 

Technical Architecture section... describe in technical details the new solution and how it will solve the outline problems. Be detailed here... diagrams are always an asset. A developer should be able to read this section and understand what they need to do while you not being there

Every time a value is changed in the Situation component is changed, the values are stored in a React state hook. A useEffect is "listening" to this state for a change which makes an API POST request to a endpoint called "/api/situation.js". Every time the useEffect is called, it automatically re-renders the page. This endpoint receives the situation state hook as a JSON object and stores it in a cookie as a serialized string. This cookie is used in the back-end as a way to manage the benefit list.

On page load, the cookies are read and stored in the react state hook as well as selecting the values in the Situation component.


## Testability, Monitoring and Alerting 

Since the Situation component engages with multiple parts of the system, many tests are created. To start, we have unit tests for both the Drawer component (situation container) and the DrawerItem component. Both components have accessibility unit tests using jest-axe, and a simple unit test to ensure they are displayed on the page.

Next, End-to-End test needs to be implemented when making the API request to set the cookies. this test should ensure that when values are changed in the Situation component, the cookies are set accordingly. 

## Additional Impacts
 
examples:
* Will this require an increase resources ( Devs, DevOps ect )
* Any security implications ? 
* Does this need to be communicated in any way to effected stakeholders ? 


## Open Questions 

Any open questions that can't be currently addressed


 