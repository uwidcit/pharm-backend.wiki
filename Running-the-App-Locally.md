Step 1: Ensure you have an instance of MySQL server on your PC.

For example, download and use XAMPP and run MySQL Server and Apache Server.

Step 2: Install virtual environment and activate. (source venv/bin/activate; assuming virtual enivronment is named venv)

Step 3: pip3 install -r requirements.txt

Step 4: Insert DB credentials into environment.staging.json

Step 5: run in cmd: python3 manage.py initDB

Step 6: run in cmd: python3 manage.py migrate

Step 7: run in cmd: python3 manage.py upgrade

Step 8: run in cmd: python3 manage.py addProducts