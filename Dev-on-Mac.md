If you're like me and wish to do dev on a Mac, then the RPi.GPIO python package will not install with pip since it requires a raspberry pi to install on.  Here is a simple hack:

- Do the usual setup: clone the repo, setup a virtual environment, etc.
- Then edit the requirements.txt file and remove the RPi.GPIO line
- `pip install -r requirements.txt`
- now create a `RPi` directory in the root of coolio
- `touch __init__.py`
- edit `GPIO` with your favourite text editor and add the following to it:
```
BOARD = 1
OUT = 1
IN = 1

def setmode(a):
   print a
def setup(a, b):
   print a
def output(a, b):
   print a
def cleanup():
   print 'a'
def setwarnings(flag):
   print 'False'
```

