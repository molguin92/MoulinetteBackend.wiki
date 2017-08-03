# Moulinette backend service.

## Deployment instructions:

### Required software:
1. Python 3.5+
2. Virtualenv
3. PostgreSQL/MySQL
4. (Optional) Autoenv

### Preparing the environment:
1. Create a virtual python environment in the root folder and activate it:
    
    ```bash
    # virtualenv --python=3.5 ./venv
    # . venv/bin/activate
    ```
    
2. Install Python libraries:
    
    ```bash
    (virtualenv) pip install -r requirements.txt
    ```
    
3. Create a new database:
    
    ```bash
    # createdb MOULINETTE
    ```
    
4. Set the appropiate environment variables in the .env file (DATABASE_URL must, obviously, 
point to the previously created database):
    
    ```bash
    export DATABASE_URL='postgresql://localhost/MOULINETTE'
    export SECRET_KEY='ultrasecretmegakey'
    ```

5. Parse the .env file. If autoenv is installed, this should be done automatically when you enter the directory. However, if you edit the file you'll have to re-parse it manually:

    ```bash
    source .env
    ```
    
    **WARNING: DON'T VERSION THE .env FILE**

    That is, don't push new versions of it on git. ONLY EDIT IT LOCALLY ON THE SERVER, otherwise the password to the 
    database will be public for everyone to see.

5. Create the database scheme:
    
    ```bash
    (virtualenv) python migrate.py db init
    (virtualenv) python migrate.py db migrate
    (virtualenv) python migrate.py db upgrade
    ```
    
    Also, after every change to the database model, run the last two commands 
    again.
    
### Running the application:
1. Locally, for testing purposes:
    
    ```bash
    (virtualenv) python moulinette_run.py
    ```
    
2. Using gunicorn, a (very) lightweight HTTP server:
    
    ```bash
    (virtualenv) gunicorn moulinette:app
    ```
    
3. For deployment on buho, use a terminal multiplexer such as screen along with gunicorn. buho has an Apache server pointing http://buho.dcc.uchile.cl/moulinette to 0.0.0.0:5000 so the backend must run on that port:

    ```bash
    (virtualenv) screen -d -m gunicorn -w 4 -b 0.0.0.0:5000 moulinette:app
    ```


