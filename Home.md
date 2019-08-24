# GSoC 2019   Progress Report
Following Wiki page provide details about the work done during the GSoC 2019 which includes.
- Contributions made in EvalAI-ngx project during each phase of GSoC.
- Contributions made in EvalAI project corresponding to the task of EvalAI-ngx project.
- Details of each contribution along with the PR.
- Status of the contributions.
- About the work which is in progress.

Useful links
- [GSoC- Final presentation](https://docs.google.com/presentation/d/1muHMBLR25H0Ox7c7IS5BjTO0HlSfYTMDRndV89LPu0E/edit?usp=sharing)
- [Contributions](https://github.com/Cloud-CV/EvalAI-ngx/commits?author=sanketbansal)

# Phase 1
## Tasks completed

### 1. Angular-CLI: Upgrade Angular-CLI version from 5 to 7 [#125](https://github.com/Cloud-CV/EvalAI-ngx/pull/125)
- The project has been upgraded to latest angular-CLI version.
- Required config files have been updated according to the latest version.
- Angular version related bug present in api.service.ts has been removed.
- The test cases have been modified to solve the issues of fake routing.

### 2. Visible scroll-top button and smooth scroll on privacy-policy page [#111](https://github.com/Cloud-CV/EvalAI-ngx/pull/111)
**For issue 106:**
- Added Z index value to the scroll top button.
- Reduce the z-index valu of the footer to 0.
- Implemented smooth scroll for scroll top button.
- Made the main content scroll smoothly on clicking nav content.

![Screenshot (40)](https://user-images.githubusercontent.com/17106489/54498313-d5267700-492b-11e9-8583-6583d6b7eaba.png)

**For issue 107:**
- Added the scroll bar in the nav container of privacy policy page.
- CSS property max-height has been added in the nav container div.

![Screenshot (44)](https://user-images.githubusercontent.com/17106489/54882104-af91f400-4e7c-11e9-8fb6-24533fbca0cc.png)

- Added smooth scroll for scroll-top button
![evalai_edit_0](https://user-images.githubusercontent.com/17106489/54697673-f669ac00-4b53-11e9-9f5c-4499256d1bbb.gif)

- Added smooth scroll for the nav content.
![cloudcv](https://user-images.githubusercontent.com/17106489/54855549-d76a4600-4d1c-11e9-8129-92275327123f.gif)


***
### 2. Pre commit hook [#165](https://github.com/Cloud-CV/EvalAI-ngx/pull/165)
- Added pre-commit package for creating pre-commit hooks using package.json
- Added pre-commit hook for linitng.

### 3. Added base styles [#182](https://github.com/Cloud-CV/EvalAI-ngx/pull/182)
- Added base styles required for different components in the project.

### 4. Modified the Auth pages [#139](https://github.com/Cloud-CV/EvalAI-ngx/pull/139)
- Modified login and signup components to make UI similar to current evalAI UI.
- Added reset-password component reset the password using UI.

![Screenshot from 2019-06-05 22-48-40](https://user-images.githubusercontent.com/17106489/59004895-58e45700-87e9-11e9-9173-b2fa020345d6.png)
![Screenshot from 2019-06-05 22-49-05](https://user-images.githubusercontent.com/17106489/59004905-600b6500-87e9-11e9-9cf4-a1296743828b.png)

### 5. Modified homepage [#140](https://github.com/Cloud-CV/EvalAI-ngx/pull/140)
- Modified the home component to make its UI similar to current EvalAI UI.

![Screenshot from 2019-06-05 22-01-50](https://user-images.githubusercontent.com/17106489/59005824-f9884600-87ec-11e9-9baf-6c70dc87cfa1.png)
![Screenshot from 2019-06-05 22-01-58](https://user-images.githubusercontent.com/17106489/59005833-04db7180-87ed-11e9-900c-1187d661d191.png)
![Screenshot from 2019-06-05 22-02-05](https://user-images.githubusercontent.com/17106489/59005840-102e9d00-87ed-11e9-8694-220e69de9541.png)

### 6. Added side bar component [#159](https://github.com/Cloud-CV/EvalAI-ngx/pull/159)
- Added side bar as utility component for the side bar in the Dashboard UI.

### 7. Modified dashboard page [#141](https://github.com/Cloud-CV/EvalAI-ngx/pull/141)
- Modified dashboard page UI to make it similar to the current EvalAI UI.
- Dashboard-content component added for specific dashboard functionality in the dashboard UI.
![Screenshot from 2019-06-06 00-30-19](https://user-images.githubusercontent.com/17106489/59008724-30645900-87f9-11e9-92b9-11e8eb59d1eb.png)

# Phase 2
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

### 7. Stop participation in the challenge [#189](https://github.com/Cloud-CV/EvalAI-ngx/pull/189)
- Added feature to stop participation in the challenge by the challenge host.

### 8. Toggle leaderboard visibility [#195](https://github.com/Cloud-CV/EvalAI-ngx/pull/195)
- Added feature to toggle the leaderboard visibility from the challenge phase component by the challenge host.
![toggleleaderboard](https://user-images.githubusercontent.com/17106489/63299397-ae39eb80-c2a3-11e9-8c8f-cd91f81efe13.gif)

# Phase 3
## Tasks Completed

### 1. Make all submissions public in challenge by the host [#188](https://github.com/Cloud-CV/EvalAI-ngx/pull/188)
- Added feature in challenge component for the host to make all submissions of the challenge public.
- Fixed the issue in the API to allow the host update visbility of any submission of the challenge [#2424](https://github.com/Cloud-CV/EvalAI/pull/2424).

![Screenshot from 2019-07-25 09-17-54](https://user-images.githubusercontent.com/17106489/61877488-1f60cb80-aebd-11e9-9bab-7855f5783d50.png)

### 2. Export specific fields [#192](https://github.com/Cloud-CV/EvalAI-ngx/pull/192)
- Added feature to export specific fields of all submissions.
![Screenshot from 2019-07-27 08-54-36](https://user-images.githubusercontent.com/17106489/61994730-5fa28400-b04c-11e9-8dcc-36cd7679d700.png)

### 3. Unique link for filtered leaderboard entries [#205](https://github.com/Cloud-CV/EvalAI-ngx/pull/205)
- Added feature to filter the leaderboard entry on the basis of the day and make a unique link for that filtrered leaderboard.
![uniqueleaderboard](https://user-images.githubusercontent.com/17106489/63229786-3a7bde00-c1d2-11e9-85dc-675df98a402a.gif)

### 4. Collapsible leaderboard-table UI [#206](https://github.com/Cloud-CV/EvalAI-ngx/pull/206)
- Modified the leaderboard table into collapsible one.
- Added Method name, Method Description, Project URL, Publication URL into collapsible UI.
![tableleaderboard](https://user-images.githubusercontent.com/17106489/63230970-cac21f00-c1e2-11e9-9b97-93050aecaa96.gif)

### 5. Added test cases [#204](https://github.com/Cloud-CV/EvalAI-ngx/pull/204)
Added new test cases for
- Login component.
- Signup component.
- Reset password component.
- Host analytics component.
- Reset password confirm component.
- Verify email component.
- Challenge create component.
- Dashboard-content component.
- Challenge list component.
- Team list component.
- Increased code-coverage from 51% to 63.4%.

## Tasks in progress
### 1. Create new analytics dashboard
- Creating a new analytics dashboard for rank and submission analysis of participant and host.
- Required [APIs](https://docs.google.com/document/d/1wyfwp9t0znPdWzyYGbNvQFCo_2xfLhNZAK4quKN-2RQ/edit?usp=sharing) for analytics .
- Desired UI of Dashboard analytics.
![dashboard-analytics](https://user-images.githubusercontent.com/17106489/63463716-be7cd280-c42b-11e9-94bd-40f6cef42536.png)