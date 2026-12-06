# Requirements

## User Needs

### User Stories

- As a driver, I want to search for car parks that are in a certain area.
- As a driver, I want to know if a car park has free parking or not.
- As a driver, I want to filter by capacity so I know there are likely to be available parking spaces.
- As a driver, I want to view operating times beforehand so I know the car park is right for my journey.
- As a driver, I want to compare different car park information to find a suitable match.

### Actors

- **User/Driver:** The primary user that searches, filters and compares car parks.
- **Administrator:** Someone who is responsible for correctly managing the dataset used by my application.
- **Open Data Bristol:** The provider of the data.

### Use Cases

| **UC1** | **Search and Filter Car Parks** |
|---|---|
| **Description** | Allows users to appropriately find a suitable car park based on their requirements. |
| **Actors** | User/Driver |
| **Assumptions** | The dataset has been appropriately managed and is working. |
| **Steps** | The user opens the application. The system displays the list of car parks. The user searches for a car park or uses the various filters to narrow down the results. The system handles the search and filter queries. The system displays suitable car parks based on the queries. |
| **Variations** | If no car parks are found, the system displays a message notifying the user that no car parks have been found. |
| **Non-functional** | The filters and search bar should be easy to use and navigate. |
| **Issues** | The completeness and maintenance of the data relies on Open Data Bristol. |

| **UC2** | **View Car Parks** |
|---|---|
| **Description** | Allows users to view different car park information in order to find a suitable match. |
| **Actors** | User/Driver |
| **Assumptions** | The dataset has been appropriately managed and is working. |
| **Steps** | The user opens the application. The system displays the list of car parks. The user selects a car park. The system displays the car park details, such as operating times, capacity and location. |
| **Variations** | If information is missing for a certain car park, the system replaces it with a default message stating that the information is unavailable. |
| **Non-functional** | The car park information should be clearly laid out and easy to read and navigate. |
| **Issues** | The completeness and maintenance of the data relies on Open Data Bristol. |

| **UC3** | **Compare Car Parks** |
|---|---|
| **Description** | Allows users to compare different car park information in order to find a suitable match. |
| **Actors** | User/Driver |
| **Assumptions** | The dataset has been appropriately managed and is working. |
| **Steps** | The user opens the application. The system displays the list of car parks. The user can filter down the results or browse the list. The user selects multiple car parks to compare. The system displays their information in easy-to-read columns, including operating times, capacity and location. |
| **Variations** | If information is missing for a certain car park, the system replaces it with a default message stating that the information is unavailable. |
| **Non-functional** | The car park information should be clearly laid out and easy to read and navigate. |
| **Issues** | The completeness and maintenance of the data relies on Open Data Bristol. |

Your Use-Case diagram should include all use cases.

![Use-Case Diagram](images/use-case.png)

## Software Requirements Specification

### Functional Requirements

| **ID** | **Requirement** | **Use Case** |
|---|---|---|
| **FR1** | The system shall load and process the Open Data Bristol Car Parks dataset. | UC1 |
| **FR2** | The system shall display the available car parks to the user. | UC1 |
| **FR3** | The system shall allow users to search for car parks by name, location, payment method, capacity and operating times. | UC1 |
| **FR4** | The system shall display the available information for a car park when the user selects it. | UC2 |
| **FR5** | The system shall allow the user to select multiple car parks for comparison. | UC3 |
| **FR6** | The system shall indicate when information is unavailable. | UC2 / UC3 |

### Non-Functional Requirements

| **ID** | **Requirement** | **Quality Attribute** | **Use Case** |
|---|---|---|---|
| **NFR1** | The system shall provide a clear interface that allows users to navigate the search and filtering features easily. | Usability | UC1 |
| **NFR2** | The system shall display search and filter results within 2 seconds under normal operating conditions. | Performance | UC1 |
| **NFR3** | The system shall use clearly contrasting, correctly sized and consistently aligned elements. | Accessibility | UC1 / UC2 / UC3 |
| **NFR4** | The system shall handle missing data from the dataset without crashing. | Reliability | UC1 / UC2 / UC3 |
| **NFR5** | The system shall display correctly across different screen sizes. | Compatibility | UC1 / UC2 / UC3 |
