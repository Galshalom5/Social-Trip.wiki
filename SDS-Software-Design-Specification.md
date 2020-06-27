# 1. Main Product Features 
***

## Introduction Document Goals
According to the use cases we described on the Use Case page before, we'll build a guideline scheme for our project.

This Document will describe the system architecture.
The goal of the design page is:
* Preparation for the realization of our software.
* Help us to split the tasks of the implementation between team members.
* Checking correctness of software design.
* Save coding cumbersome
* Realizing preparation clearly code
* Focus on the developments we should think about in advance before we start coding.
## 2. Architecture Diagrams
![](https://user-images.githubusercontent.com/44848577/81478408-e2847c00-9225-11ea-9525-e664b473fbb0.png)
***
## 3. Class Diagrams
![](https://user-images.githubusercontent.com/44848577/81478510-aa316d80-9226-11ea-9d1b-a403182f49fd.png)
***
## 4. Risk Management
| |risk| Description of risk| Owner | Possible impact | Prob % | Impact (L,M,H,VH) | Mitigation plan / Contingency plan |
| :---         |     :---:      |  :---:      |:---:      |:---:      |:---:      |  :---:      |      ---: |
| Date Last Updated: |27/06/2020|
| Test Description: |Upload the same photo twice. |
| Pre Conditions: |Upload event Functionality works properly.|
| Test Steps: |1. Enter Admin area 2. Upload event |
| Test Data(inputs): |Photo path |
| Expected Results: | Upload the event and the photo to the firebase. |
| Actual Results: |Photo was uploaded.|
| Pass / Fail: | Pass|