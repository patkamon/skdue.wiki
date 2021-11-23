## Retrospective List
* [End of Iteration 1](#End-of-Iteration-1)
* [End of Iteration 2](#End-of-Iteration-2)
* [End of Iteration 3](#End-of-Iteration-3)
* [End of Iteration 4](#End-of-Iteration-4)
* [End of Iteration 5](#End-of-Iteration-5)
* [End of Iteration 6](#End-of-Iteration-6)

## End of Iteration 1

### What we've done
* Create Calendar API.
* Create calendar and add events to it.
* Search for calendar.

### What are the problems we met and the reason of it.
* We introduced new tools for our project like Django Rest Framework and Vue, so we spent a lot of time just to study these things.
* We confused about Vue component names since we didn't made agreement about component naming.

### What went wrong or need improvement
* Search feature can only search for calendar, but not for events.
* API which is return a list of events in specific calendar does not return 404 (not found) for not exist calendar.
* Current app template is just some components stitched together.

## End of Iteration 2

### What we've done
* Improve search feature, now it's able to search for event.
* Create app template, now our application is well organized.
* Create mockup registration form for authentication system in next iteration.
* Deploy our first version.

### What are the problem we met and the reason of it
* Deployment is harder than we think, we have to find various solution of deployment methods that are appropriate to our project (Django + Vue).
  * Solutions that we researched
  1. Heroku (our first deployment method as same as the proposal) -> It's not working.
  2. Heroku (backend) + Vercel (frontend) -> Successfully deploy frontend.
  3. DigitalOcean -> Successfully deploy but manually done.

### What went wrong or need improvement
* History of application is not working properly. When clicking to go back, application does not go back to previous state but URL above dose.
* From deployment, the application use `http`, so we must change it to `https`.
* Time preset for event creation in calendar would be a great thing to add.

## End of Iteration 3

### What we've done
* Apply authentication system to our application.
* Redesign domain model and create new version of API.
* Add new models according to new domain model.

### What are the problems we met and the reason of it
* We have to modify Django authentication before we can apply it in our application. This task is about one day late from estimation.
* Since authentication is the feature that we think it necessary for other new model we need to add. 
Actually, those model required `User` model which we can use it without authentication (we can add it later), 
but we noticed it and planned our task again

### What went wrong or need improvement
* In our Discord (team's meeting and discussing place), 
when someone mention the others with tag like `#ISP21`, we should provide some signal like put sicker on or reply the message.
So that sender is able to know that who acknowledge the message.
* Add test that related to authentication.
* Add limitation to custom tag in event creation. Now user can create many custom tag as many as they want.
* Write API documentation for new version of API.

### Recommendations from TA
* Remove branches that we definitely don't use them again.
* Change the pull request approve method from 👍 (thumb up) to view and approve from git review change.
* Add tag/label to issue.  

## End of Iteration 4

### What we've done
* Add tag filter.
* Improve side bar to show more information.
* Add follow system (a button at sidebar).
* Modify navigation bar to handle login/logout button.
* Add different view between private and public view.
* Deploy second version.

### What are the problems we met and the reason of it
* Authentication is usable for back-end, but it doesn't work for front-end.
Because this authentication not allow us to use the data across website (API - front-end).
The solution is change old authentication to token based authentication, 
so that whenever front-end want to use data, just request for token and set it as header.

### What went wrong or need improvement
* There are three type of tag, but one of them, the custom tag, does not implement yet.
* History of application is not working properly. When clicking to go back, application does not go back to previous state but URL above dose.
* When you repeatedly refresh the page, it'll blinking. 
When you repeatedly click Skdue logo (go to private), it'll log you out.
These happen because web application can't load the data quick enough.

### Recommendations from Mr. James, our instructor.
* OpenAPI can be use to create API documentation.

## End of Iteration 5

### What we've done
* Add edit/remove event template.
* Add event detail API for private view with `GET`, `PUT`, and `DELETE`.
* Add follow list in application template.
* Add user setting page.
* Edit test for token based authentication.
* Prepare Google Calendar API.

### What are the problems we met and the reason of it
* Default image in user setting page can't be uploaded from front-end to back-end after loaded from database.
To fix this, loaded image should convert into base64 before sending it back through Http-Form.

### What went wrong or need improvement
* Google OAuth can't be use in front-end site, because wrong using of link, 
after we found this we redesign and this design will be implement in next iteration.
* Late work for handle error.
* In user configuration (setting) part, tag color configuration is not completed.
* After preparation for Google API, Design of using API is first main thing to implement.

## End of Iteration 6

### What we've done
* Add tag, theme, and user configuration.
* Add edit/remove abilities to events.
* Add Google Calendar API and ability to sync event to database.
* Change follow status model by adding calendar field.

### What are the problems we met and the reason of it
* Google OAuth was not working in deployment application, because we ran `flow.run_local_server(port=8040)`
which redirect an authentication page on local machine (deploy machine in this case).
So we have to redesign methods to access google authentication URL. [Ref](https://google-auth-oauthlib.readthedocs.io/en/latest/reference/google_auth_oauthlib.flow.html)
* Follow status API not returns event tag, so some features that related to tag or implemented this iteration
might had some problem.

### What went wrong or need improvement
* `django-allauth` module has problem with Google Calendar API integration.
* Handle error prompt does not handle wrong URL.
* User setting template and event sync button need improvement.