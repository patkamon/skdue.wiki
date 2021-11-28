# Pre Requirement

| Module     | Required version |
| ----------- | ----------- |
| Python      | 3.7 or higher      |
| Django   | 3.2.6 or higher       |

# Cloning the Repository
```
git clone https://github.com/patkamon/skdue.git
```
# Setup and activate virtual environment
### Step 1: install virtual environment for your project.
```
pip install virtualenv
```
### Step 2: Create the virtaul environment.
```
virtualenv venv
```
### Step 3: activate virtual environment.  
**Mac OS/Linux**
```
source venv/bin/activate
```
**Windows**
```
venv\Scripts\activate
```
### Step 4: Install the dependencies that used in this project.
```
pip install -r requirements.txt
```
# Django `.env` file for dev
*  Django 
>  DEBUG = Debug mode of django.    
>  SECRET_KEY = Secret key for your database.
- Server
> ALLOWED_HOSTS = The server for front-end.   
> CORS_ALLOWED_ORIGINS = The server for back-end.
- Google API  
Note: you have to set up your project on Google Cloud Platform before using google authentication.  
> CLIENT_ID = Your google project cliend id.   
> SECRET = Your google project secret key.  
```
DEBUG = True
SECRET_KEY = this-is-my-secret-key-not-safe
ALLOWED_HOSTS = 127.0.0.1
CORS_ALLOWED_ORIGINS = http://localhost:8080
CLIENT_ID = your-google-project-cliend-id
SECRET = your-google-project-secret-key
```
Place this file in <code>../skdue/mysite</code>  
Note: You can use only register and log in through Django and if you want to use Google authentication: [Google API](#Google-API).
# Installing Vue 
### Step 1: Install vue.
```
npm install -g @vue/cli
```
### Step 2: Get into calendar_vue for install the dependency.
```
cd calendar_vue
```
### Step 3: Install the dependency.
```
npm install
```
# Set up database
### Step 1: Migrate the database.
```
python manage.py migrate
```
### Step 2: Load the data from fixture.
```
python manage.py loaddata calendar_deploy_3
```
# Running the server
### Step 1: Use one terminal for run server of the back-end to explore the api.
```
python manage.py runserver
```
### Step 2: Use other terminal to run server for front-end to explore vue.
```
cd calendar_vue
```
```
npm run serve
```
Note: After this step if you doesn't create Google project you won't be able to login with google and sync the event in google calendar to Skdue calendar but you still can create and login through Skdue form.

# Google API
Skdue calendar is using Google calendar API to sync the event in the google calendar to Skdue calendar. Before you can use the google API you need to create your project first [Google Cloud Console](https://console.cloud.google.com/).
### Step 1: Register google cloud console
For using the google API you need to register to Google Cloud Platform. [step for register](https://developers.google.com/workspace/guides/create-project)
### Step 2: Create your project
Create your project name and set the [Authorized JavaScript origins and Authorized redirect URIs](https://drive.google.com/file/d/1XbwcTUecJCt7xEY95aQ1mOSgGmmTGJZd/view?usp=sharing) for google API.
### Step 3: Enable Google Calendar API
For using the google calendar API, you need to go to [API Library](https://console.cloud.google.com/apis/library) and search for <code>Google calendar API</code> and looking for that name the [make it enable](https://drive.google.com/file/d/1DAgAt2tfMhplJkN0WLWC7ma6S9Rjgec8/view?usp=sharing).
### Step 4: Set Client ID and Client secret to .evn
[Client ID for Web application](https://drive.google.com/file/d/1XXdqfrKHg5KEQs5fVVXUBQIxFamUauFh/view?usp=sharing) take those two Client ID and Client secret on top right of page to the .env in Skdue project.
### Step 5: Download the credentials file
After create the project in Google cloud console going to Google cloud console to down [credentials file](https://console.cloud.google.com/apis/credentials)   
[Example page to download](https://drive.google.com/file/d/10FAoAtuDOYSJrfRunENFyxffUbozc2kI/view?usp=sharing)
### Step 6: Location the credential file
After you download the credentilas file from google please rename to <code>credentials.jason</code> then locate that file in google_oauth directory. 