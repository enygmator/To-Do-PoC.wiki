# This is how the app works:
Let us for a moment become the CPU and see everything we have to go through to get our app working.
1. So first, We use `pip install` to install the app
2. When, we `pip install` it, the `setup.py` gives information to the installer as to how to install the app and its properties like, author, names, etc. (`from setuptools import setup`)
3. Next we open the `Python environment console` which we will use to execute the lines:
```python
import ToDo as T
T.Start()
```
3. `T.Start()` exists in `init.py` as
`from .Controllers.WebServer import Start`
So, now we must got to `Start()` in `WebServer.py` whhich is in `Controllers`. The `.` before the `Controllers` is for telling the app, `Controllers` is in the same directory as `init.py` itself.
[Goto Start()](/Internal-App-DOCS/App-Structure/App-Working-Explanation/WebServer.py#this-is-the-start-function%2C-which-creates-an-instance-of-the-web-server-and-runs-it%3A)
# 4. The app stops:
When the app returns, it is finished executing in `init.py` and then the `Python CLI` resumes for any other operation the user wishes to perform.

# THE END