## List of URL
* [CalendarList](#CalendarList)
* [CalendarEventList](#CalendarEventList)
* [CalendarEventDetail](#CalendarEventDetail)
* [Search](#Search)

### CalendarList
* url: `/api/calendar/`  
* `GET` Request: return a list of all calendars  

example response:  
```json
[
    {
        "id": 1,
        "name": "Holidays",
        "slug": "holidays",
        "get_absolute_url": "/holidays"
    },
    {
        "id": 2,
        "name": "Homework",
        "slug": "homework",
        "get_absolute_url": "/homework"
    }
]
```  
* `POST` Request: create new calendar  

example request data:
```json
{
    "name": "new calendar"
}
```  
example response data:  
```json
{
    "id": 3,
    "name": "new calendar",
    "slug": "new-calendar",
    "get_absolute_url": "new-calendar",
    "status": "success",
    "msg": "calendar created"
}
```  

### CalendarEventList
* url: `api/calendar/<calendar_slug>`
* `GET` request: return list of all events in a calendar  

example response data:  
```json
[
    {
        "id": 1,
        "name": "Halloween",
        "slug": "halloween",
        "get_absolute_url": "/holidays/halloween",
        "description": "Happy halloween!",
        "start_date": "2021-10-31T00:00:00Z",
        "end_date": "2021-10-31T23:59:59Z"
    },
    {
        "id": 2,
        "name": "Columbus Day",
        "slug": "columbus-day",
        "get_absolute_url": "/holidays/columbus-day",
        "description": "Happy Columbus Day!",
        "start_date": "2021-10-11T00:00:00Z",
        "end_date": "2021-10-11T23:59:59Z"
    }
]
```  
* `POST` request: create new event in a calendar  

example request data:  
```json
{
    "name": "new holiday",
    "description": "this is a new holiday",
    "start_date": "2021-10-13 00:00:00",
    "end_date": "2021-10-13 23:59:59"
}
```  
example response data:  
```json
{
    "id": 3,
    "name": "new holiday",
    "slug": "new-holiday",
    "get_absolute_url": "/holidays/new-holiday",
    "description": "this is a new holiday",
    "start_date": "2021-10-13T00:00:00Z",
    "end_date": "2021-10-13T23:59:59Z",
    "status": "success",
    "msg": "calendar event created"
}
```  

### CalendarEventDetail
* url: `/api/calendar/<calendar_slug>/<event_slug>`
* `GET` request: return detail of a event in a calendar  

example response data:
```json
{
    "id": 1,
    "name": "Halloween",
    "slug": "halloween",
    "get_absolute_url": "/holidays/halloween",
    "description": "Happy halloween!",
    "start_date": "2021-10-31T00:00:00Z",
    "end_date": "2021-10-31T23:59:59Z"
}
```

### Search
* url: `api/calendar/search`
* `GET` request: return calendars and events that are not private

example response data:
```json
{
    "calendar": [
        {
            "id": 1,
            "name": "Holidays",
            "slug": "holidays",
            "get_absolute_url": "/holidays"
        },
        {
            "id": 2,
            "name": "Homework",
            "slug": "homework",
            "get_absolute_url": "/homework"
        }
    ],
    "event": [
        {
            "id": 1,
            "name": "Halloween",
            "slug": "halloween",
            "get_absolute_url": "/holidays/halloween",
            "description": "Happy halloween!",
            "start_date": "2021-10-31T00:00:00Z",
            "end_date": "2021-10-31T23:59:59Z"
        },
        {
            "id": 3,
            "name": "Math homework 1",
            "slug": "math-homework-1",
            "get_absolute_url": "/homework/math-homework-1",
            "description": "Don't forget to submit math homework number 1 on this day",
            "start_date": "2021-10-20T00:00:00Z",
            "end_date": "2021-10-20T23:59:59Z"
        },
        {
            "id": 2,
            "name": "Columbus Day",
            "slug": "columbus-day",
            "get_absolute_url": "/holidays/columbus-day",
            "description": "Happy Columbus Day!",
            "start_date": "2021-10-11T00:00:00Z",
            "end_date": "2021-10-11T23:59:59Z"
        }
    ]
}
```