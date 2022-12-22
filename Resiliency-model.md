# Resiliency model

## Component Interaction Diagram
![Diagram_3](https://user-images.githubusercontent.com/44254379/209223341-0687946a-5b84-4a6e-97fa-0ff9a3e5a439.png)

## RMA Workbook
| ID | Component / Dependency Interaction | Interaction Description |
| --- | --- | --- |
| 1 | Frontend App -> API | Make GET/POST/PATCH/PUT request to API |
| 2 | API -> DB  | CRUD operations |
| 3 | API -> Firebase | Upload user data |

## RMA Workbook
| ID | Component / Dependency Interaction | Failure Short Name | Failure Description | Response |
| --- | --- | --- | --- | --- |
| 1 | Frontend App -> API | Non-Existence::DNS | Failure in DNS lookup, either DNS not working or lookup does not return record for the service. ATM is down or broken | Return error to the client |
| 1 | Frontend App -> API | BadAuth::ServerCertificate | Invalid or expired server certificate | Return error to the client |
| 1 | Frontend App -> API | Latency from service | Slow response, server timeout | Return error to the client |
| 1 | Frontend App -> API | Service internal error | API detected internal failure and returned 500 | Return error to the client |
| 1 | Frontend App -> API | Invalid data | Incorrect response from the service, invalid or empty data | Return error to the client |
| 2 | API -> DB  | DB connection errors | DB connection error | Return error to the client |
| 3 | API -> Firebase | Bad credentials | Invalid credentials | Return 500 error to the client |