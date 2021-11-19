## Django `.env` file for dev
```
DEBUG = True
SECRET_KEY = this-is-my-secret-key-not-safe
ALLOWED_HOSTS = 127.0.0.1
CORS_ALLOWED_ORIGINS = http://localhost:8080
CLIENT_ID = your-google-project-cliend-id
SECRET = your-google-project-secret-key
```
## Install Django and Vue 
```
# activate virtual environment
source venv/bin/activate
```
```
# install dependencies
pip install -r requirements.txt
```
```
# install vue
npm install -g @vue/cli
```
```
# install dependencies
cd calendar_vue
npm install
```
## Set up database
```
# setup database
python manage.py migrate
python manage.py loaddata calendar_test_data_3
```
## Running server
```
# run server and explorer api
python manage.py runserver
```
```
# run frontend sever
npm run serve
```