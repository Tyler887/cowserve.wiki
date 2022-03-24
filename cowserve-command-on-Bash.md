You may be bored having to look for `cowserve.py` because you don't really know the location of it. To force Bash to identify `cowserve` as an alias to the Python 3 script (`cowserve.py`), add the following to your Bash init script (which can be modified just by running `editor ~/.bashrc` which is mapped to your preferred TUI/GUI editor, mostly GNU nano):
```bash
alias cowserve="python3 <Cowserve directory>/cowserve.py"
```

The 3 can be omitted if Ubuntu is used and you have installed the APT package `python-is-python3` or (even without using Ubuntu) you have manually aliased `python` to `python3`.

Don't simply run it in Bash, else it will only apply to your current Bash session.