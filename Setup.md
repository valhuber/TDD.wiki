The usual (if cryptography fails, get a recent version of pip):
```
python -m venv venv
source venv/bin/activate  # windows venv\Scripts\activate
pip install -r requirements.txt
```
The tests perform cascade delete operations.  You must alter the `models.py` file [as described here](https://github.com/valhuber/ApiLogicServer/wiki#edit-modelspy-referential-integrity-eg-sqlite).

This should enable you to run launch configuration `ApiLogicServer`.

To simplify debugging, this procedure is simpler:
1. Open and terminal window and `python api_logic_server_run.py`  # starts the server
2. Run Launch Configuration:
   * **Debug Behave Logic**
   * **Report Behave Logic**

Or, open a terminal window and:
```
cd test/behave
behave
```



&nbsp;&nbsp;

# Example 1

This diagram illustrates:
1. A running TDD test
2. Generating `behave/results` log files with rules trace and rule use

<figure><img src="https://github.com/valhuber/TDD/blob/main/images/example-1.png?raw=true"></figure>
