## Fast Create a folder structure
----------------------------------

├─ app/
│ ├─ init.py
│ ├─ main.py
│ └─ schemas.py
├─ data/ # put Kaggle diabetes.csv here
├─ model/ # trained model + metrics will be saved here
├─ frontend/
│ └─ simple/
│ └─ index.html
├─ train_model.py
├─ requirements.txt
├─ Dockerfile
├─ docker-compose.yml
└─ README.md

## Run the following command for windows to create the file and folder structure
-----------------------------------------------------------------------------
# Create folders
mkdir app, data, model, frontend, frontend\simple

# Create files inside app/
ni app\__init__.py -ItemType File
ni app\main.py -ItemType File
ni app\schemas.py -ItemType File

# Create frontend file
ni frontend\simple\index.html -ItemType File

# Root-level files
ni train_model.py -ItemType File
ni requirements.txt -ItemType File
ni Dockerfile -ItemType File
ni docker-compose.yml -ItemType File
ni README.md -ItemType File


## Then populate the files with the code
--------------------------------------

## Then put the data.csv in the data folder
----------------------------------------


## Run the following command for the FastAPI backend
-------------------------------------------------

python -m venv env
 .\env\Scripts\activate
python.exe -m pip install --upgrade pip
pip install -r requirements.txt
python train_model.py

# To see the code running in swagger interface
--------------------------------------------
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

# Deploy the code to docker 
------------------------
docker-compose build
docker-compose up

## Create a fornt-end using lovable by giving the main.py model code and instruction
---------------------------------------------------------------------------------
## Connect the code with git hub
--------------------------------
## Clone the code to directory 
-------------------------------

## For react front -end to run the following command
--------------------------------------------------
npm i
npm install
npm run dev