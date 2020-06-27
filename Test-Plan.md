/
# Test Plan
| Test ID:  |01|
| ------------- | ------------- |
| Date Last Updated: |27/06/2020|
| Test Description: |Upload the same photo twice. |
| Pre Conditions: |Upload event Functionality works properly.|
| Test Steps: |1. Enter Admin area
 2. Upload event |
| Test Data(inputs): |Photo path |
| Expected Results: | Upload the event and the photo to the firebase. |
| Actual Results: |Photo was uploaded.|
| Pass / Fail: | Pass|


| Test ID:  |02|
| ------------- | ------------- |
| Date Last Updated: |27/06/2020|
| Test Description: |Load Gallery speed test. |
| Pre Conditions: |Navigate to gallery.|
| Test Steps: |1. Upload photos 2. Navigate to gallery page and check load time |
| Test Data(inputs): |Photos |
| Expected Results: | Load within 5 seconds. |
| Actual Results: |Upload within 9 seconds.|
| Pass / Fail: | Fail|