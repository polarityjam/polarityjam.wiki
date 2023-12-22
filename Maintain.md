<a name="top" />

[**HOME**](Home.md) » [**Maintain**](maintain)


The page probably does not provide useful information to you unless you are an administrator of the polarityjam suite.
Nevertheless, you are welcome to browse through.

### MDC deployment
Polarityjam ist hosted on an MDC intern vritual machine. To make deployment as secure as possible, the repository itself has to be stored behind access controlled walls. MDC provides an intern repository service based on bitbucket. 

To deploy a new version of polarityjam the repository in the bitbucket service has to be updated. Follow these steps to update the repository. 
Note: You have to have access to a) the MDC git service and b) the polarityjam repository on that service. 

1. clone the repository
`git clone https://github.com/polarityjam/polarityjam.git`
2. add the MDC git remote
`git remote add mdc_deployment https://git.mdc-berlin.de/scm/ida/polarityjam.git`
3. push to the new remote
`git push mdc_deployment <branch>`

where `<branch>` is the branch you want to push to the remote. Usually `main`.

Note: You need the credentials of the https://git.mdc-berlin.de service and have access to the repository. Do not use your github credentials!

### Integrated Development Environment

If you want to develop features for the feature extraction pipeline i recommend you to use an IDE for that.
The following steps might help you:
- Install PyCharm (best IDE i have seen)
- Clone polarityjam repository
- open new project in PyCharm and open the folder "polarityjam" INSIDE the git repository as project
- add a conda environment as the project interpreter (file -> settings -> Project -> Project Interpreter)
- add a configuration (top right corner) to run things within the IDE

Happy developing!

### Manual PyPi Release polarityjam

perform following steps:

- increase version in setup.cfg
- increase version in src/polarityjam/__init__.py
- increase version in album_solutions/solution.py
- check the development status in setup.cfg is what you want it to be!
- make sure setup.cfg version and __init__.py and solution.py are IDENTICAL!
- build the documentation: see /docs/requirements.txt, then run `make html` 
- commit the changes to dev branch 
- open a pull request in the browser
- tag the current commit: `git tag -a vX.X.X -m "polarityjam version X.X.X"`
- push the tag: `git push origin --tags`
- via broser merge pull request

to then upload to pypi:
- checkout main 
- create new conda environment
- `rm -rf dist/
- `python setup.py sdist bdist_wheel`
- check package by: `pip install dist/polarityjam-X.X.X.tar.gz
- `polarityjam_test`
- twine upload `twine upload dist/*`

### alter readthedocs integration
- make sure your account for readthedocs (https://readthedocs.org/accounts/login/?next=/dashboard/) is connected to the polarityjam repository (e.g. you are listed as maintainer)
- under project settings you can alter the project settings -> for example you can change the branch from which the documentation is build!
