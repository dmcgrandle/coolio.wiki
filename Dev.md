Setting up dev environment.  Needs to be developed on a Raspberry Pi.  Suggest using vscode and ssh development.

- Install latest Raspian 64 bit version on Pi, headless (no desktop needed).
- Update to latest with `sudo apt update`, then `sudo apt upgrade`
- Set up [passwordless ssh](https://www.raspberrypi.com/documentation/computers/remote-access.html) connectivity.
- [Generate a new SSH key for Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key)
- add the key to github so you can clone repos directly to and from the Raspberry Pi.
- Install python-dev and git: `sudo apt install python-dev git`
- fork the repo to your own github user, and then clone it to your home dir on the pi: `git clone git@github.com:<your_git_username>/coolio.git`
- Voila!  You have all the code.  You'll need to make a few more changes so things will run:

