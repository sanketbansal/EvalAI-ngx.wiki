## Tasks Completed
### 1. Modified analytics [#186](https://github.com/Cloud-CV/EvalAI-ngx/pull/186)
- Added host analytics page for the current version of EvalAI.

### 2. Modified challenge list [#143](https://github.com/Cloud-CV/EvalAI-ngx/pull/143)
- Challenge list HTML file modified to make its UI similar to the current EvalAI application.
- Modified logic to display hosted challenges UI.
- Challenege list styles are changed by using the styles ported from current EvalAI project.
- Publiclist component and challenge card component are also modified correspondingly.
- Some utility component like side-bar and dash-footer component have been added.
![Screenshot from 2019-06-11 13-01-23](https://user-images.githubusercontent.com/17106489/59292429-0ec8fe80-8c4b-11e9-9918-46aec6a7f0c4.png)

### 3. Modified team list component to view/create teams [#149](https://github.com/Cloud-CV/EvalAI-ngx/pull/149)
- Modified the UI to look similar to the current EvalAI application.
- Changes made in logic to create and select the host team to create challenge.
- Changes made in loader UI to show status of the application processing.
- Changes made in logic to create/ select team for participation in challenge.
![Screenshot from 2019-06-16 10-44-56](https://user-images.githubusercontent.com/17106489/59565862-49091600-9026-11e9-8a38-045e04564ed1.png)

### 4. Modified challenge create page [#150](https://github.com/Cloud-CV/EvalAI-ngx/pull/150)
- Changes made in UI to make it look similar to current Eval AI application.
- Changes made in challenge service to subscribe for API callback of create challenge method.
- Changes made in the logic to handle the file upload and show related errors and toast.

![Screenshot from 2019-06-16 10-49-54](https://user-images.githubusercontent.com/17106489/59566014-1233ff80-9028-11e9-9c73-94c7cce96d5b.png)

### 5. Collapsible challenge submission table UI [#187](https://github.com/Cloud-CV/EvalAI-ngx/pull/187)
- Modified challenge submission table into a collapsible one.
- Fields like status, stderr_file, stdout_file, submission_result_file are displayed outside collapsible
rest data remains inside collapsible.
![Screenshot from 2019-07-22 16-32-03](https://user-images.githubusercontent.com/17106489/61666679-2366d080-aca6-11e9-940e-d02bd20be6a1.png)

### 6. Collapsible table UI feature for view all submission [#196](https://github.com/Cloud-CV/EvalAI-ngx/pull/196)
- Added feature for the viewAllChallengeSubmission component to make table collapsible.

### 7. Export specific fields [#192](https://github.com/Cloud-CV/EvalAI-ngx/pull/192)
- Added feature to export specific fields of all submissions.
![Screenshot from 2019-07-27 08-54-36](https://user-images.githubusercontent.com/17106489/61994730-5fa28400-b04c-11e9-8dcc-36cd7679d700.png)