# Backend

These docs are for the `backend` folder i.e. the Django Project.  
If you are looking for some other docs, then please refer [here](https://github.com/anubhav06/eatit/wiki/Documentation).  

The backend folder is a Django Project called `"backend"`

The project structure for the Django App (backend) is shown below:


    .
    ├── backend                       # Django Project called "backend"  
    │  ├─ __init__.py                  
    │  ├─ asgi.py
    │  ├─ settings.py
    │  ├─ urls.py
    |  └─ wsgi.py
    |
    ├── eatit                         # Django app called "eatit"  
    │  ├─ api                         # A separate folder of API to deal with the API requests 
    │  │  ├─ __init__.py
    │  │  ├─ serializers.py           # Functions to serialize python data
    │  │  ├─ urls.py                  # API endpoints
    │  │  └─ views.py                 # View functions for the corresponding URL's
    │  ├─ migrations
    │  │  └─ ...
    │  ├─ __init__.py
    │  ├─ admin.py
    │  ├─ apps.py
    │  ├─ models.py                   # Models for the "eatit" app
    │  ├─ tests.py                    # Tests for the "eatit" app
    |  └─ views.py
    |
    ├── restaurants                   # Django app called "restaurants"
    │  ├─ api                         # A separate folder of API to deal with the API requests
    │  │  ├─ __init__.py
    │  │  ├─ serializers.py           # Functions to serialize python data
    │  │  ├─ urls.py                  # API endpoints
    │  │  └─ views.py                 # View functions for the corresponding URL's
    │  ├─ migrations
    │  │  └─ ...
    │  ├─ __init__.py
    │  ├─ admin.py
    │  ├─ apps.py
    │  ├─ models.py                   # Models for the "restaurants" app
    │  ├─ tests.py                    # Tests for the "restaurants" app
    |  └─ views.py   
    | 
    ├── example.env                   # env file without credentials
    ├── manage.py                     # Standard Django project's file
    ├── Procfile                      # For Heroku deployment
    └── requirements.txt              # Contains all the dependencies



***


This Django Project has 2 apps, namely `eatit` and `restaurants`.  
The `eatit` app is responsible for the end users, the one's who browse through the food items, and purchase them.  
The `restaurants` app is responsible for the restaurant owners, the one's who partner with us, and list their food items on our platforms, and receive payments on selling them.

## 1. `eatit`

You will notice that there is a new folder called `api` in addition to the standard Django's App files.  
This folder is responsible for all the API endpoints.

**urls.py -** This file defines all the API endpoints for the "eatit" app  
**views.py -** This file specifies the view functions for the corresponding URL routes  
**serializers.py -** This file contains classes to serialize the current data in Python objects into JSON objects 

### Overall Working
DRF is used in the backend while User authentication is done using JWT. Various API endpoints are defined in the `url.py` file, whereas the corresponding view functions are available in the `views.py` file. View functions perform the required backend operations and then return the data to the frontend in a JSON format. The data conversion, from Python objects to JSON objects, is done using serializers available in `serializers.py` file

## 2. `restaurants`

You will notice that there is a new folder called `api` in addition to the standard Django's App files.  
This folder is responsible for all the API endpoints.

**urls.py -** This file defines all the API endpoints for the "restaurants" app  
**views.py -** This file specifies the view functions for the corresponding URL routes  
**serializers.py -** This file contains classes to serialize the current data in Python objects into JSON objects 

### Overall Working
DRF is used in the backend while User authentication is done using JWT. Various API endpoints are defined in the `url.py` file, whereas the corresponding view functions are available in the `views.py` file. View functions perform the required backend operations and then return the data to the frontend in a JSON format. The data conversion, from Python objects to JSON objects, is done using serializers available in `serializers.py` file