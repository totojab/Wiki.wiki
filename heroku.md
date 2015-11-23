Heroku
======

Heroku est un service de cloud computing de type plate-forme en tant que service (BAAS).


## Links
[Heroku Python tutorial](https://devcenter.heroku.com/articles/getting-started-with-python) 

## Build a Python server on Heroku

Install Python, pip and virtualenv running: ```pip install virtualenv```.  
Create a [free Heroku account](https://signup.heroku.com/identity).  
Install [postgres](https://devcenter.heroku.com/articles/heroku-postgresql#local-setup).

## Heroku CLI
Install heroku toolbelt.   
run ```heroku login```to login on terminal.   
cd into your git project's directory, and run ```heroku create```. Now you have a new remote called 'heroku' where you can directly push your code running: ```git push heroku master``` 

To open the page of your project on your default browser: ```heroku open```.   
To see on terminal the logs of your heroku app: ```heroku logs --tail```.   

#### Dependencies
Heroku recognizes an app as a Python app by the existence of a *requirements.txt* file in the root directory. You can create one by running ```pip freeze```.  
When an app is deployed on Heroku, it installs the dependencies specified in this file.

To do it locally:
```bash
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt --allow-all-external
```