# Installing Receiptionist

Receiptionist is written in Python using the Flask framework.

# Run with Docker (Recommended)
## Install Prerequisites
### Docker
You will need to have ![Docker](https://docs.docker.com/engine/install/) installed on your machine.

### Install Steps
1. Clone this repo: `git clone https://github.com/mjstierman/receiptionist.git`
2. Then change into the repo directory: `cd receiptionist`
3. Create the Docker image: `docker build . -t receiptionist`
4. Run the docker container: `sudo docker run -p 8000:8000 receiptionist`
5. Open the app in your browser: `http://localhost:8000`

# Run Locally (not recommended)
## Install Prerequisites
### Python 3
You may need to install Python3 and pip

`apt install python3 python3-pip`

Your distribution may vary

### sqlite3
`apt install sqlite3`

## Clone this repo
Clone the repo somewhere on your PC.

`git clone https://github.com/mjstierman/receiptionist.git`

then change into the repo directory

`cd receiptionist`

## Create a Python3 virtual environment
`python3 -m venv ./venv`

Activate the virtual environment

`source /venv/bin/activate` 

Change to the ./src directory

`cd src`

Install the Python packages

`pip install -r requirements.txt`

## Run the app
Create a blank database

`sqlite3 app.db < static/schema.sql`

Run the app

`flask --app app --debug run`

Click on the link in your terminal to open in your browser

` * Running on http://127.0.0.1:5000`