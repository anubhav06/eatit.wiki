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

