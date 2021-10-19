***Replace default README File***
**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 



***Replace default favicon File***
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 



***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.



***Create About Links on the Home Page***
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 



***Sign Up Functionality***
**User Story**
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 



***Login Functionality***
**User Story**
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 



***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



***Demo Login Functionality Complete***
**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



***Auth Styling Complete***
**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 



***Creating a profile***
**User Story**
As a User, I would like to be able to create a user profile so that I can start watching content and have/manage my own watchlists. 
**Acceptance Criteria**
- [ ] After signing up, redirected to a page that asks 'Who's Watching?'. A big plus button will be shown that says 'Add Profile'. 
- [ ] When button is clicked, redirects to "Choose Avatar" page where they get to choose an avatar. Will be horizontal rows of pictures from various anime and possibly categorized by different series.
- [ ] In the top right corner will be a fixed position button that says 'Skip' and pressing that will give you a default avatar.
- [ ] After choosing an avatar or skipping, user gets redirected to the 'Add Profile' page.
- [ ] Shows a single input text field to enter a profile name with button below to save. 
- [ ] Also shows chosen avatar next to form with an edit button over it. 
- [ ] Clicking the edit button will take the user back to the avatar page. 
- [ ] After filling out the profile name field and clicking save, the user finally gets redirected back to the 'Who's Watching?' page with the new profile shown with avatar and name. 



***Creating a profile error handling***
**User Story**
As a Developer, I want to validate the profile name form being submitted so my users have a good experience when using my application. 
- [ ] If the form is empty, the form gets rejected. 
- [ ] A message is displayed to the end user indicating that they must enter a profile name. 


***Updating a profile***
**User Story**
As a User, I would like to be able to edit a user profile so that I can change the name or avatar to my liking. 
**Acceptance Criteria**
- [ ] In the "Who's watching page", an 'EDIT PROFILES' button will be in the upper right corner.
- [ ] Clicking this button redirects the user to a similar looking page with the main header being "Edit Profiles" and sub header being "Select a profile to edit". The user profile avatars now have an edit button next to them.
- [ ] Clicking an avatar will redirect you to that profile's edit profile page. 
- [ ] The edit profile page will show the profile name already displayed in a single input text field ready to be edited. 
- [ ] The profile's avatar will also be shown with an edit button over it. 
- [ ] clicking the avatar will take you back to the avatar page to select a new one. 
- [ ] Selecting one will bring you back to the edit profile page with the new avatar. 
- [ ] A "DONE" button will be shown in the upper right corner of the page.
- [ ] Clicking this button will finalize the changes and take them back to the "Who's watching page".



***Updating a profile error handling***
**User Story**
As a Developer, I want to validate the profile name form being submitted so my users have a good experience when using my application. 
- [ ] If the form is empty, the form gets rejected. 
- [ ] A message is displayed to the end user indicating that they must enter a profile name. 



***Deleting a profile***
**User Story**
As a User, I would like to be able to delete a user profile so that I can get rid of unused or unwanted ones. 
**Acceptance Criteria**
- [ ] In the "Edit Profile" page, there will be a button below the profile name form that says "Delete Profile". 
- [ ] Clicking this button will trigger a modal to pop up.
- [ ] This modal will have a header that says "Delete [username]'s profile?" The sub-header text will say "Profile watchlist will also be deleted. There is no way to undo this." 
- [ ] There will be two buttons saying CANCEL and DELETE. 
- [ ] Clicking CANCEL will take the user back to the edit profile page. 
- [ ] Clicking DELETE will delete the profile and take the user back to the "Who's Watching?" page with the other user profiles.



***Creating a Watchlist***
**User Story**
As a User, I would like to be able to create a watchlist so that I can start watching content and have/manage my own watchlists. 
**Acceptance Criteria**
- [ ] While logged in, users will see a "Watchlist" link on the navbar. 
- [ ] Clicking this will bring users to the watchlist page.
- [ ] The watchlist page will have a big plus button that says "Add a watchlist". 
- [ ] Clicking the button will open a modal with a form that says "Name your watchlist" with a single input text field and a CANCEL and SAVE button below it. 
- [ ] Clicking Cancel will take the user back to the watchlist page
- [ ] Filling out the form and saving will take the user back to the create a watchlist page with the new watchlist there.
- [ ] Users will then be able to add to their watchlist via a button on a show's details page. 



***Creating a watchlist error handling***
**User Story**
As a Developer, I want to validate the watchlist name form being submitted so my users have a good experience when using my application. 
- [ ] If the form is empty, the form gets rejected. 
- [ ] A message is displayed to the end user indicating that they must enter a profile name. 



***Updating a watchlist***
**User Story**
As a User, I would like to be able to edit a watchlist so that I can change the content in the watchlist or the name of the list to my liking whenever I want. 
**Acceptance Criteria**
- [ ] Clicking on a watchlist will redirect the users to that watchlist page with the shows they've added to it.
- [ ] In the upper right corner of the modal is a button that says 'edit'.
- [ ] This will bring up the same modal/page with the name being shown in an editable single input text field, and the shows in the list being shown with an "x" or "delete" button (undecided still) below each one.
- [ ] Clicking the "x" or "delete" button will take the show off of the watchlist.
- [ ] In the upper right corner will be two buttons that say "DELETE" and "DONE".
- [ ] Clicking "DONE" will finalize the changes and bring the user back to the same watchlist page.



***Updating a watchlist error handling***
**User Story**
As a Developer, I want to validate the watchlist name form being submitted so my users have a good experience when using my application. 
- [ ] If the form is empty, the form gets rejected. 
- [ ] A message is displayed to the end user indicating that they must enter a profile name. 



***Deleting a watchlist***
**User Story**
As a User, I would like to be able to delete a watchlist so that I can get rid of unused or unwanted ones. 
**Acceptance Criteria**
- [ ] Continuing from the Updating a watchlist section, when users click "DELETE" a modal will pop up.
- [ ] This modal will have a header that says "Delete this watchlist?"
- [ ] There will be two buttons below it reading CANCEL and DELETE. 
- [ ] Clicking CANCEL will take the user back to the edit watchlist page. 
- [ ] Clicking DELETE will delete the watchlist and take the user back to the main watchlist page.