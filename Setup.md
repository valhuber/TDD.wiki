This project is the API Logic Server sample.  Install and run as described below.


&nbsp;&nbsp;

## 1. Install API Logic Server

Installation differs slightly, depending on whether you are using `venv` or docker.

&nbsp;&nbsp;

#### 1a. Using 'venv`

If you are using `venv`: the usual (if cryptography fails, get a recent version of pip):
  
```
python -m venv venv
source venv/bin/activate  # windows venv\Scripts\activate
pip install -r requirements.txt
```

&nbsp;&nbsp;

#### 1b. Or, using Docker

If you are using docker, just accept the default docker (must be current).

```
cd TDD         # directory of API Logic Server projects on local host

# Start (installs if required) the API Logic Server docker container
docker run -it --name api_logic_server --rm -p 5656:5656 -p 5002:5002 -v ${PWD}:/localhost apilogicserver/api_logic_server

ApiLogicServer create-and-run --project_name=/localhost/ApiLogicProject --db_url=
````

&nbsp;&nbsp;

## 2. Start the API Logic Server

Open the project in VS Code, and run launch configuration `ApiLogicServer`.

&nbsp;&nbsp;

## 3. Execute the TDD Test

Run launch configuration `Debug Behave Logic`.

&nbsp;&nbsp;

## 4. Run the TDD Report

Run Launch Configuration `Report Behave Logic` to create `report_behave_logic.md`.  Examine in your IDE.


# Appendix - Additional Steps

### Fix `models.py` for cascade delete
  
The tests perform cascade delete operations.  The `models.py` file was altered [as described here](https://github.com/valhuber/ApiLogicServer/wiki#edit-modelspy-referential-integrity-eg-sqlite).

&nbsp;&nbsp;

>  Key Take-away: instead of weeks of effort, you have an Admin App and API, ready for business user collaboration.

&nbsp;&nbsp;

# TOC Generation

You can generate a github toc:

1. [Install this](https://github.com/ekalinin/github-markdown-toc?msclkid=24c30cd2a92111ecbe3b66f6ed11f3d7)
2. Run like this:

```
cd TDD
./gh-md-toc readme.md
```