# Rocket Eagle Test Plan 

Change Log
| Version | Date of Change | By | Description 
|---|---|---|---|
|   |   |   |   |

--------------------------------


[**1. Introduction**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#1-introduction)  
[1.1 *Scope*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#11-scope)  
[1.2 *Quality Objective*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#12-quality-objective)   
[1.3 *Roles and Responsibilities*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#13-roles-and-responsibilities)  

[**2. Test Methodology**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#2-test-methodology)    
[2.1 *Overview*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#21-overview)   
[2.2 *Test Levels*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#22-test-levels)  
[2.3 *Test Completeness*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#23-test-completeness)

[**3. Test Deliverables**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#3-test-deliverables)    

[**4. Resources & Environment Needs**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#4-resource--environment-needs)  
[4.1 *Testing Tools*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#41-testing-tools)  
[4.2 *Testing Environment*](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#42-test-environment)  

[**5. Terms/Acronyms**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan#5-termsacronyms)

--------------------------------

## *1. Introduction*  
As Rocket Eagle is a game, testing methodology is different from other more standard applications. Testing a game is mainly done manually, there are usually teams of people that are paid to play the game in unusual ways to find bugs in the game and report back to the developers how it happened. Another very common way to test video games is to release them as betas and gain feedback and bug reports from the community over a short period of time, usually just 1 weekend. 
Unfortunately, we are assuming that these methodologies are not accepted in school which is sad. So we will be using testing methods when it is possible in our code. Some examples specific to our game could include that the time it took for the user of the game to play the game is accurate (more important once multiplayer is implemented) and ensuring that purchases using BirdCoin work properly.
Workflow will consist of working on our own branches and pushing into the dev branch. Dev will be the branch that consists of the most up to date code. Main will be the officially released code that is stable (hopefully). In this way we can commit changes to dev without affecting the stable version. Merges from dev to main, which will be performed every other day, will run Github Actions to run tests and help ensure the quality of the project. The reason that we are not running tests more often is money, Github only allows for a certain amount of time to use their Actions server.

### **1.1 Scope**  
**In Scope**  
The features in our testing scope are:
* Menu System
* Single Player Game 
* Currency System 
* Customization Purchasing 
* Customization 
* Multiplayer Latency
* Multiplayer Game

**Out-Of-Scope**
The features out of our testing scope are:
* Bounds Checking of the Player 

### **1.2 Quality Objective**  
The objectives of our testing are:
* Ensuring the APT conforms to functional and nonfunctional requirements 
* Ensuring the AUT meets the quality specifications defined by our client 
* Ensuring bugs and other issues are identified and fixed before they go live 
* User stories meet our acceptance criteria 
* Game mechanics perform as expected 

### **1.3 Roles and Responsibilities**
| Name | Net ID | GitHub Username | Roles |
| ---- | ------ | ----------------| ----- |
| David | penner75| penner75| Developer, Tester, Team Lead |
| John | hieber65 | joeboby | Developer, UX Design Lead, Tester |
| Kory | mccarth9 | mccarko | Level Designer, Developer |
| Britt| barberb3 | brittbarber | Developer, tester |

--------------------------------

## *2. Test Methodology*
### **2.1 Overview**  
We will be using an agile methodology for our testing. We chose this because  
* we are able to test parts of our game separately (game mechanics, currency, main menu, etc.)
* we want to ensure there are no bugs being introduced throughout our development 
* we have the ability to switch between developing features and writing tests
* we have the control to decide what is currently high priority to test 

### **2.2 Test Levels**    
* Unit tests will be written for the unity scripts 
* Integration Tests between scripts and objects and the currency and customization system 
* System tests will be written to verify players can play the game without issues
* Acceptance tests will be written to verify that user stories are fully implemented
 
### **2.3 Test Completeness**
* All Manual cases executed and pass
* All open bugs are fixed or will be fixed in next release
* Bugs are reported and a plan for when they will be fixed is created 

--------------------------------

## *3 Test Deliverables*  
[Test Plan](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Test-Plan)   
[Manual Test Plan](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/manual-test-plan)  
[Acceptance Tests](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Acceptance-Tests)
--------------------------------

## *4 Resource & Environment Needs*  
### **4.1 Testing Tools**

### **4.2 Test Environment**  
**Hardware Requirements** 
* 64-bit Windows 10
 
**Software Requirements**
* Unity 2020.2.2fl

--------------------------------

## *5 Terms/Acronyms*
| Term/Acronym | Definition |
| ------------ | ---------- |
| API          | Application Program Interface|
| AUT          | Application Under Test |
| BirdCoin     | In game currency |

--------------------------------
