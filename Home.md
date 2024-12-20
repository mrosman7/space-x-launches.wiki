# Space X Launches Application wiki

## Overview 
This wiki provides information on the Space X application, it's requirements, user stories, timelines and blockers.

## User stories / requirements
* User should be able to see a list SpaceX launches
* User should be able to sort the launches by launch order
* The user should be able to page through the results
* The user should be able to click on the row to be given the option to view and navigate to populated media links (webcast, youtube, etc) provided in the API response
* All components, services and their methods, inputs and outputs should be tested via unit testing 

## Working Backwards Plan
| Task     | LOE(days)     | Notes               | Status |
| -------- | ------- | -------------------------| --------
| Angular & Typescript ramp up| 1.5    | Read through Angular documentation and watched/did Angular tutorials | Complete
| Create simple app | <1    | Created simple Angular app via Angular CLI | Complete
| Test small change| <1    | Tested small changes in App to ensure that it was working accordingly | Complete
| Create Home component | <1    | Created Home component and began to build out the basic structure of the app | Complete
| Create Grid component | 1     | Created Grid component via AG Angular Grid. This required additional hours of effort for reading AG Angular documentation | Complete
| Modify Grid to meet requirements    | 2    | Adding filtering, pagination and formatting to grid | Complete 
| Creating API Service | < 1 | Adding API service to be used in Grid component to call SpaceX API. | Complete |
| Call API via service | < 1 | Call SpaceX API via API service and format JSON response to fill Grid. | Complete  |
| Popup components and learning Angular State | 2 | Users should be able to click on a row and view additional information. Research into this functionality will take <1 days. | Complete  |
| Implement popup component & state management service | 1 | Implement solution from above | Complete  |
| Create Images page | 1 | Create images page to render list of images for a particular launch | Complete  |
| Unit tests | 2 | Research and implement best practices for unit testing in Angular | Work in Progress |
| Clean up and review code | 1 day | Review code and cleanup, add comments and refactor where necessary | Complete |

## Learnings 
* Angular and everything that comes with it!
* Better understanding of Typescript
* Jasmine/Karma testing framework

## Notes, Blockers & Challenges 
### [Challenge] Handling State 
* Having experience in React and React Native I was fairly familiar with the idea of state, how to set state and update state.
* In Angular V19 I was introduced to the concept of services -- which ended up being the way that I handled the state in my application.
* I quickly realized that one of the main pros of creating state service was that accessing and updating app state throughout each of the components was much easier and much more intuitive than what I had experienced in React. 
* I was able to call the Space X API, update the app state with the Launch info and access that state, or the state of single launches within the larger `Launch[]` in other components used to load image pages and popups. 

### [Blocker/Challenge] Unit Tests
* The unit tests framework that came with Angular V19 was with Jasmine and Karma. I am on a windows machine but use WSL, which meant that I needed to configure my application a little differently so that I could access the test report in Chrome headless 
* The unit themselves in Karma were by far the biggest challenge for me. I attempted to break down these tests by building out my `setup`, `act`, `assert` sections
* The main challenge with these unit tests was trying to understand how to set up the component and services tests with all of the dependencies, imports needed in order to compile the component. 
* The testing frameworks I have worked with in the past (mainly JUnit with Mockito) has helped me understand how to build out the tests with methods like `Mockito.verify(dependency).doSomething("input")`. However, it's very clear that this is simply something that I need and want more practice on. In languages I am familiar with testing is one of my favorite parts of coding! 
* Another challenge I faced with unit tests was when to write them. The best practice is to adopt a test-driven development approach and write tests first. However, for this application I was learning as I went. I started from the bare bones application, played around with the application and built it up piece by piece. In a real world environment I would take the extra time during that process to understand the testing framework and allow those tests to *help me* build out the application, rather than trying to write much more complicated tests at the end. 

### [Notes] `TODO` Tags
* Throughout the codebase you will see a number of `TODO` comments where I have indicated tasks that I did not have time to complete. Some of these items were tagged with `TODO` because they did not seem necessary to the functionality of the application and others (for example, a number of unit tests) are requirements that should be completed at a later date.
* A majority of the `TODO` tags are for unit tests that I did not have time to complete. A goal of mine is to continue to learn this Jasmine/Karma testing framework and complete unit testing

## Stretch Goals
* E2E testing - the main integration test would be between our service and the API 
* Create functionality for users to create profiles, perhaps for the astronauts 
* Integrate with database to store flight information for each astronaut
