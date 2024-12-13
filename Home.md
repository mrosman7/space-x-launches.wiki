# Space X Launches Application wiki

## Overview 
This wiki provides information on the Space X application, it's requirements, user stories and timelines and blockers.

## User stories
* User should be able to see a list SpaceX launches
* User should be able to sort the launches by launch order
* The user should be able to page through the results
* The user should be able to click on the row to be given the option to view and navigate to populated media links (webcast, youtube, etc) provided in the API response

## Requirements
* User should be able to see a list SpaceX launches in a sortable (by launch order) grid
* The columns of the grid should be Flight Number, Launch Year, Rocket Name, and Details
* The user should be able to page through the results
* For a given launch, the user should be able to click on the row to be given the option to view and navigate to populated media links (webcast, youtube, etc) provided in the API response
* Unit testing 


## Working Backwards Plan
| Task     | LOE(days     | Notes               | Status |
| -------- | ------- | -------------------------| --------
| Angular & Typescript ramp up| 1.5    | Read through Angular documentation and watched/did Angular tutorials | Complete
| Create simple app | <1    | Created simple Angular app via Angular CLI | Complete
| Test small change| <1    | Tested small changes in App to ensure that it was working accordingly | Complete
| Create Home component | <1    | Created Home component and began to build out the basic structure of the app | Complete
| Create Grid component | 1     | Created Grid component via AG Angular Grid. This required additional hours of effort for reading AG Angular documentation | Complete
| Modify Grid to meet requirements    | 1    | Adding filtering, pagination and formatting to grid | In Progress
| Creating API Service | .5 | Adding API service to be used in Grid component to call SpaceX API. | Complete |
| Call API via service | .5 | Call SpaceX API via API service and format JSON response to fill Grid. | In Progress |
| 


## Notes/Blockers 
* I am looking into/deciding if I should also create a Row component. As of 12/13 the JSON response from the API is being formatted into the Grid in the grid component itself. In previous applications I have made in React I will have a separate Row component that will be created for each object in the JSON response and then added to the Grid. However, with the AG Angular Grid this does not seem necessary.

## Stretch Goals
TBD
