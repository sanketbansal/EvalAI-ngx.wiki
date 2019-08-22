# GSoC 2019   Progress Report
Following Wiki pages provide details about the work done during the GSoC 2019 which includes.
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