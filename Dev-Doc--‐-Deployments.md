* Make a pull request to merge updates into GitHub master branch
    * Automated script (located in <root>/.github/workflos/deploymnet-clean.yml) will run to remove test folders and data not desired for the production server and merge the results into the production branch
* SSH into the production server
    * `cd mar-did`
    * This dir is connected to the mar-did production branch
    * `git fetch`
    * `git pull`
    * Run migrations if required: `uv run manage.py migrate`
    * Run collect static if required: `uv run manage.py collectstatic`
    * Restart the Mardid service: `sudo systemctrl restart mardid`
