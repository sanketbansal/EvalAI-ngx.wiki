# GSoC 2019 - Progress Report

## Phase 1

## Task completed

### 1. Angular-CLI: Upgrade Angular-CLI version from 5 to 7 [#125](https://github.com/Cloud-CV/EvalAI-ngx/pull/125#issue-268552574)
- The project has been upgraded to latest angular-CLI version.
- Required config files have been updated according to the latest version.
- Angular version related bug present in api.service.ts has been removed.
- The test cases have been modified to solve the issues of fake routing.

### 2. Visible scroll-top button and smooth scroll on privacy-policy page [#111](https://github.com/Cloud-CV/EvalAI-ngx/pull/111#issue-261875265)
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
### 3. Modified the Auth pages [#139](https://github.com/Cloud-CV/EvalAI-ngx/pull/139#issue-285628609)
- Modified login and signup components to make UI similar to current evalAI UI.
- Added reset-password component reset the password using UI.

![Screenshot from 2019-06-05 22-48-40](https://user-images.githubusercontent.com/17106489/59004895-58e45700-87e9-11e9-9173-b2fa020345d6.png)
![Screenshot from 2019-06-05 22-49-05](https://user-images.githubusercontent.com/17106489/59004905-600b6500-87e9-11e9-9cf4-a1296743828b.png)

### 4. Modified homepage [#140](https://github.com/Cloud-CV/EvalAI-ngx/pull/140#issue-285633239)
- Modified the home component to make its UI similar to current EvalAI UI.

![Screenshot from 2019-06-05 22-01-50](https://user-images.githubusercontent.com/17106489/59005824-f9884600-87ec-11e9-9baf-6c70dc87cfa1.png)
![Screenshot from 2019-06-05 22-01-58](https://user-images.githubusercontent.com/17106489/59005833-04db7180-87ed-11e9-900c-1187d661d191.png)
![Screenshot from 2019-06-05 22-02-05](https://user-images.githubusercontent.com/17106489/59005840-102e9d00-87ed-11e9-8694-220e69de9541.png)

### 5. Modified dashboard page [#141](https://github.com/Cloud-CV/EvalAI-ngx/pull/141#issue-285647326)
- Modified dashboard page UI to make it similar to the current EvalAI UI.
- Dashboard-content component added for specific dashboard functionality in the dashboard UI.
![Screenshot from 2019-06-06 00-30-19](https://user-images.githubusercontent.com/17106489/59008724-30645900-87f9-11e9-92b9-11e8eb59d1eb.png)


### 6. Modified challenge list [#143](https://github.com/Cloud-CV/EvalAI-ngx/pull/143#issue-287186483)
- Challenge list HTML file modified to make its UI similar to the current EvalAI application.
- Modified logic to display hosted challenges UI.
- Challenege list styles are changed by using the styles ported from current EvalAI project.
- Publiclist component and challenge card component are also modified correspondingly.
- Some utility component like side-bar and dash-footer component have been added.
![Screenshot from 2019-06-11 13-01-23](https://user-images.githubusercontent.com/17106489/59292429-0ec8fe80-8c4b-11e9-9918-46aec6a7f0c4.png)

![Screenshot from 2019-06-11 13-01-30](https://user-images.githubusercontent.com/17106489/59292462-24d6bf00-8c4b-11e9-8302-0684ef335009.png)

![Screenshot from 2019-06-12 14-47-47](https://user-images.githubusercontent.com/17106489/59377889-1c50b800-8d21-11e9-8267-bd99241fe02d.png)

### 7. Modified team list component to view/create teams [#149](https://github.com/Cloud-CV/EvalAI-ngx/pull/149#issue-288630684)
- Modified the UI to look similar to the current EvalAI application.
- Changes made in logic to create and select the host team to create challenge.
- Changes made in loader UI to show status of the application processing.
- Changes made in logic to create/ select team for participation in challenge.
![Screenshot from 2019-06-16 10-44-43](https://user-images.githubusercontent.com/17106489/59565856-3f7fae00-9026-11e9-9d99-4031927ade97.png)
![Screenshot from 2019-06-16 10-44-56](https://user-images.githubusercontent.com/17106489/59565862-49091600-9026-11e9-8a38-045e04564ed1.png)

### 8. Modified challenge create page [#150](https://github.com/Cloud-CV/EvalAI-ngx/pull/150#issue-288631495)
- Changes made in UI to make it look similar to current Eval AI application.
- Changes made in challenge service to subscribe for api callback of createChallenge method.
- Changes made in the logic to handle the file upload and show related errors and toast.

![Screenshot from 2019-06-16 10-49-36](https://user-images.githubusercontent.com/17106489/59566010-0b0cf180-9028-11e9-8790-246b4a60b7ec.png)

![Screenshot from 2019-06-16 10-49-54](https://user-images.githubusercontent.com/17106489/59566014-1233ff80-9028-11e9-9c73-94c7cce96d5b.png)
