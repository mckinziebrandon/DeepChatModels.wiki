## Heroku
 Here we will include some notes from using Heroku and going through the tutorial. 

### Getting Started with Heroku

#### Tutorial Overview

* Setup: 
    * Clone the tutorial repo: ```git clone https://github.com/heroku/python-getting-started.git```
    * Contents (ls output): 
    ```
        gettingstarted
        hello
        Procfile
        app.json
        README.md
        manage.py
        requirements.txt
        runtime.txt
        Procfile.windows
    ```

* [Deployment](https://devcenter.heroku.com/articles/getting-started-with-python#deploy-the-app):
    + Create app on Heroku, which creates a new git remote (check with `git remove -v`). To deploy push to heroku:
    ```
        heroku create
        git push heroku master
    ```
    + Check that at least one instance of app is running: `heroku ps:scale web=1`
    + Opening the app in a browser: `heroku open`

    



----------------
__@Ivan__: Unclear how much of the stuff below, if any, is part of the project right now. Could you update this doc describing how to use Heroku specifically for this project? 
-----------------

#### Useful Heroku commands

1. `heroku logs` : access the logs for the app whose repository you are currently in.
2. `heroku ps` : access/modify information about the number of dynos being used by the app.
    * For example `heroku ps:scale web=1` changes the number of active dynos to 1. 
    * For our free app we will only ever have 1 and are limited to 550 active hours per month.

#### Declaring Requirements

The heroku app requires a `requirements.txt` file which will install all of the dependencies of the project.

#### Running Locally

1. Start by creating a virtual environment for the app.
2. Activate the environment and try and install the dependancies. 
3. `heroku local` to run the web app.
4. Make local changes then deploy the to the web using:
    * ```git add . ; git commit -m 'message' ; git push heroku master ; heroku open  ```
