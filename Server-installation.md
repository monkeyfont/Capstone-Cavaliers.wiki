# NEW INSTRUCTIONS

Requires python2.7.13 ++ and pip 9.0.0 ++ 

1. command line: navigate to the pandemic folder. (it contains run.py and setup.py) `cd .../pandemic`

1. command line: type `pip install -r requirements.txt ` Unless using a virtualenv, this will install the required python libraries system wide.

1. To run the server, in command line: type `python run.py` Ensure it is running python27. To force python27, you could also try `py -2.7 run.py`



***
# OLD INSTRUCTIONS, ONLY USE IF THE ABOVE FAILS!
***



### Prerequisites

-- Python _**2.7**_

-- Pip for python27

To check this type 

	> pip -V

If the default pip version is for python 3, we need to force commands to use python27:
		
	> py -2.7 -m
	
so for 
		
	> pip install flask
	
it should look like 
		
	> py -2.7 -m pip install flask

### Installing the libraries

	> pip install flask
	> pip install flask-socketio
	> pip install eventlet

### Pull from github

   pull/clone the latest server files from github then navigate to /server_files

### Run the server
   open __init__.py in pycharm as a FLASK project and run it.

  **alternatively, use cmd.**

	> python __init__.py

or if you need to force python27  

	> py -2.7 __init__.py

***
