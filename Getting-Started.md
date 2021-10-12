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