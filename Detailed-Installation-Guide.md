1. Search if python 2.7 exists
  1. If not, install a python distribution, for example Anaconda or Enthought
  2. If packages are missing, try looking for them on Christoph Gohlke’s website (http://www.lfd.uci.edu/~gohlke/pythonlibs/), or the python package index PyPi (https://pypi.python.org/pypi)
2. Setup Git hub repository from github.com. May have to register and sign-in
  1. Activate “Watch,” “Star” and “Fork” on the SUave git hub webpage
  2. Look at “git branching model” on Google to learn about the “Fork” and other functions/features of Git (http://nvie.com/posts/a-successful-git-branching-model/)
2. Also install Git client on Windows machine (http://git-scm.com/download/win)
  1. Uncheck “Windows Explorer Integration” during the software install process
  2. Select “Checkout as-is, Unix-style…”
3. After installing the Git manager, launch it and obtain the git-repository URL to clone the repository to local machine (this is the repository that has been cloned in your account and the link can be copied from a small link shown at the bottom right of the page)
  1. $ git clone <git URL>
4. Install the SUAVE code from the “trunk” folder of the cloned SUAVE git repository using the following command:
  1. $ python setup.py develop
5. Next, go to any directory other than the trunk and open python from command window and type ```import SUAVE``` and then ```SUAVE.__file__``` to look at the folder where SUAVE is installed. If there is no problem importing SUAVE, then that means SUAVE has been installed properly
6. Search for “github update fork” in Google (https://help.github.com/articles/syncing-a-fork/)
  1. Click on the link in the “Tip” dialog box for necessary “upstream” commands for push and pull requests. Here are some basic commands:
    1. In the SUAVE directory which has been cloned, type “git remote –v” and it should show the “origin” directory for “fetch” and “push”. This would be your own “cloned” git repository
    2. Then add an upstream repository (the main suavecode/SUAVE repository in this case) using: “git remote add upstream <address of main repository>
    3. Then fetch updates from upstream repository: “git fetch upstream”
    4. To merge the changes, use: “git merge upstream/master”
    5. To push change, use: “git push origin master”

