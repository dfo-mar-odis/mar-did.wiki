# Note, This is a work in progress.

# Prerequisites
* Git
* Podman (for running containers)
* UV (python build tools package)
* Luck

# Steps to setup development environment
1. Checkout the project
2. Build your python environment using UV
1. Initialize your local database
    1. A docker-compose-dev.yml file is provided to create containers
    1. Podman container must be running
    1. Setup local Postgres database in a container (we'll use Podman)
        1. Run `podman compose -f docker-compose-dev.yml up -d`
        1. This creates the postgres container and should create databases for the application
        1. The application requires two databases in the container database. One to manage Django and application specific content, and one to manage application data.
    1. Setup the .env file in your local repo folder
        1. Set the MEDIA_IN and MEDIA_OUT variables to point to a local drive for file storage
        1. Setup database variables, if running locally with Podman container, the variables should be fine as they are.
    1. Run Django migrations:
        1. `uv run manage.py migrate --database=default` <-- creates the Django authentication and application tables
        1. `uv run manage.py migrate --database=core` <-- creates the tables that hold the mission and file data
        1. `uv run manage.py shell -c "from scripts import load_init_fixtures"` <-- loads the lookup tables with the initial values
    1. Create superuser `uv run manage.py createsuperuser`
    1. Run unit tests `uv run manage.py tests`
1. Start the webserver `uv run manage.py runserver 9000`
1. Open a web browser and enter localhost:9000 in the address bar
1. Have cake.

# Checkout the project
<code>git clone https://github.com/dfo-mar-odis/mardid</code>

# Build your python environment using UV
After installing UV, run `uv sync` to setup the .venv folder that contains the required packages. When working with UV replace all `python` commands with `uv run`. You can test the Django server using `uv run manage.py runserver`. This should start a server on localhost:8000, but there are more steps to setting up the database before the application can be accessed.

# Initialize the local database
## Podman must be running

## Setup local Postgres database in a container.
This assumes you have Podman installed with the podman compose extension.
In the root `/mar-did` directory use `podman compose -f docker-compose-dev.yml up --detach` this will setup the Postgres container with the expected dev arguments on the default postgres port.