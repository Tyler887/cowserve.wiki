To force Bash to identify `cowserve` as an alias to the Python 3 script (`cowserve.py`), add the following to your Bash init script (which can be modified just by running `nano ~/.bashrc`):
```bash
alias cowserve="python3 <Cowserve directory>/cowserve.py"
```
Don't simply run it in Bash, else it will only apply to your current Bash session.