Setting up dev environment.  Needs to be developed on a Raspberry Pi.  Suggest using vscode and ssh development.

- Install latest Raspian 64 bit version on Pi, headless (no desktop needed).
- Update to latest with `sudo apt update`, then `sudo apt upgrade`
- Set up [passwordless ssh](https://www.raspberrypi.com/documentation/computers/remote-access.html) connectivity.
- [Generate a new SSH key for Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key)
- add the key to github so you can clone repos directly to and from the Raspberry Pi.
- Install python-dev and git: `sudo apt install python-dev git`
- fork the repo to your own github user, and then clone it to your home dir on the pi: `git clone git@github.com:<your_git_username>/coolio.git`
- Voila!  You have all the code.  You'll need to make a few more changes so things will run:



If you use vscode, here is a suggested settings.json and launch.json:

***

settings.json:
```
{
  "python.analysis.fixAll": [],
  "files.associations": {
    "*.html": "jinja-html"
  },
  "pylint.args": [
    "\"--generated-members\", \"GPIO.*\""
  ]
}
```
launch.json:
```
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python Debug: Flask",
      "type": "debugpy",
      "request": "launch",
      "module": "flask",
      "env": {
        "FLASK_APP": "coolio.py",
        "FLASK_DEBUG": "1"
      },
      "args": [
        "run",
        "--no-debugger",
        // "--no-reload", // <-- need to remove to get background tasks to execute
        "-h",
        "0.0.0.0"
      ],
      "jinja": true,
      // "autoStartBrowser": false,
      //"console": "internalConsole",
      "redirectOutput": true
    }
  ]
```

- Then set up a virtual environment `python -m venv venv`, and activate it `. venv/bin/activate`
- Then install all the requirements: `pip install -r requirements.txt`
- You'll also need to [setup the Pi for 1-wire](https://pinout.xyz/pinout/1_wire)
- And setup the [hardware pwm library](https://github.com/Pioreactor/rpi_hardware_pwm)
- Once that is all done, reboot.
- Now init the database.  But first, need to workaround an issue.  Open up vscode and remote connect to the Pi.  Open app/__init__.py and look for the following section of code:
```
    # Restart automations if they were going when last shut down
    with app.app_context():
        from .models import Automation
        for auto in Automation.query.all():
            if auto.enabled:
                auto.start_automation()
```
- Need to comment these lines out, so we can init the db, otherwise they'll cause an error for the initial init.
- Now good to run `flask db init` in the coolio directory
- set up a migration with `flask db migrate -m 'init'`
- and upgrade with `flask db upgrade`.  This gives a blank database ready to accept data.
- Now uncomment out the lines above.
- Run and debug flask using the Python: Debug Flask configuration.

***

You should now have a running dev server running Coolio.  Hit it with a web browser and set up some Temperature Sensors, Fans and Automations.