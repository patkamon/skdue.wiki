## Django Setup
```
# activate virtual environment
source venv/bin/activate
```
```
# install dependencies
pip install -r requirements.txt
```
```
# setup database
python manage.py migrate
python manage.py loaddata calendar_data
```
```
# run server and explorer api
python manage.py runserver
```

## Vue Setup
```
# install vue
npm install -g @vue/cli
```
```
# install dependencies
cd calendar_vue
npm install
```
```
# run frontend sever
npm run serve
```
