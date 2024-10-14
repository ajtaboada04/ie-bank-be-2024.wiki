## System Overview: 

* ****Frontend****: A Vue.js app that talks to the backend via API calls to display account data and handle interactions.
* ****Backend:**** A Flask-based REST API that processes user requests, handles the business logic, and talks to the database.
* ******Database:****** PostgreSQL hosted on Azure, which stores all our data (user info, transactions, etc.).

## How they talk to each other:

* The frontend communicates with the backend through RESTful API calls.
* The backend interacts with PostgreSQL using SQLAlchemy to perform database operations.
* GitHub Actions handles the CI/CD workflow, making sure everything gets deployed correctly to Azure.