# Requirements

## User Needs

### User stories
####-As a driver I want to search for car parks that are in a certain area
####-As a driver I want to know if a car park has free parking or not
####-As a driver I want to filter by capacity so I know there is likely to be available parking spaces
####-As a drive I want to view operating times beforehand so I know the car park is right for my journey
####-As a driver I want to compare different car park information to find a suitable match

### Actors
####User/Driver: The primary user that searches, filters and compares car parks
####Administrator: Someone who is reasonable for correctly managing the dataset data for my app
####Open Data Bristol: The provider for the data

### Use Cases

| UC1 | Search and Filter Car Parks | 
| -------------------------------------- | ------------------- |
| **Description** | Allows users to appropriately find a suitable car park based on their requirements |
| **Actors** | User/Driver |
| **Assumptions** | The dataset has been appropriately managed and is working |
| **Steps** | The user opens the application. The system displays the list of car parks. The user searches a car park or uses the various different filters to narrow down the results. The system handles the search and or filter queries. The system displays suitable car parks appropriate for the queries.|
| **Variations** | If no car parks are found the system displays a message notifying the user that no car parks have been found. |
| **Non-functional** | The filters and search bar should be easy to use and navigate. |
| **Issues** | The completeness and maintenance of the data relies entirely on Open Data Bristol |

| UC2 | View Car Parks | 
| -------------------------------------- | ------------------- |
| **Description** | Allows users to view different car park information in order to find a suitable match |
| **Actors** | User/Driver |
| **Assumptions** | The dataset has been appropriately managed and is working |
| **Steps** | The user opens the application. The system displays the list of car parks. The user selects a car park. The system displays the car park details such as; Operating Times, Capacity, Location.|
| **Variations** | If information is lacking for a certain car park it will replace the information with a quick defaulted note saying the information is not available. |
| **Non-functional** | The car park information should be clearly laid out and easy to read and navigate. |
| **Issues** | The completeness and maintenance of the data relies entirely on Open Data Bristol |

| UC3 | Compare Car Parks | 
| -------------------------------------- | ------------------- |
| **Description** | Allows users to compare different car park information in order to find a suitable match |
| **Actors** | User/Driver |
| **Assumptions** | The dataset has been appropriately managed and is working |
| **Steps** | The user opens the application. The system displays the list of car parks. The user can filter down results or just look at the list. The user can quickly compare car parks with easy to read columns with information such as; Operating Times, Capacity, Location.|
| **Variations** | If information is lacking for a certain car park it will replace the information with a quick defaulted note saying the information is not available. |
| **Non-functional** | The car park information should be clearly laid out and easy to read and navigate. |
| **Issues** | The completeness and maintenance of the data relies entirely on Open Data Bristol |


TODO: Your Use-Case diagram should include all use-cases.

![Insert your Use-Case Diagram Here](images/use-case.png)

## Software Requirements Specification
### Functional requirements
####FR1: The system will load and process the Open Data Bristol Car Park Dataset | UC1
####FR2: The system will display the available car parks for the user | UC1
####FR3: The system will be able to search car parks by name, location, payment methods, capacity and operating times | UC1
####FR4: The system will be able to show the full information of the car park when the user selects it | UC2
####FR5: The system will be able to allow the user to select multiple car parks for comparison | UC3
####FR6: The system will indicate when information is not available | UC2/UC3


### Non-Functional Requirements
####NFR1: The system will provide a clear interface that allows the user to quickly navigate the search and filtering features easily | Usability | UC1
####NFR2: The system will display search and filter results under 2 seconds | Performance | UC1
####NFR3: The system will use clearly contrasting and correctly sized and aligned elements | Acessability | UC1/UC2/UC3
####NFR4: The system will handle missing data from the dataset without crashing | Reliability | UC1/UC2/UC3
####NFR5: The system will display appropriately for multiple different screen sizes | Compatibility | UC1/UC2/UC3 


