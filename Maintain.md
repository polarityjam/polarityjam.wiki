<a name="top" />

[**HOME**](Home.md) » [**Maintain**](maintain)


The page probably does not provide useful information to you unless you are an administrator of the PolarityJaM suite.
Nevertheless, you are welcome to browse through.

### MDC deployment of the PolarityJaM App
PolarityJaM is hosted on an MDC posit server https://application.posit.mdc-berlin.de.

To deploy a new version of Polarity-JaM the posit application has to be updated.
Note: You need to have access to a) the MDC posit application service and b) the PolarityJaM repository. 

1. clone the repository
`git clone https://github.com/polarityjam/polarityjam-app.git`
2. make sure that your R packages are up to date and consistent with the MDC posit server
3. change to the 'app' subfolder and create a manifest with your local R environment
`R -e "rsconnect::writeManifest()"`
4. update application
`rsconnect deploy manifest manifest.json --server https://application.posit.mdc-berlin.de --api-key <API key> --title "Polarityjam" --app-id <unique app id>`

where `<branch>` is the branch you want to push to the remote. Usually `main`.

Note: You need the credentials of the https://application.posit.mdc-berlin.de service and have access to the repository.

### Integrated Development Environment

If you want to develop features for the feature extraction pipeline I recommend you to use an IDE for that.
The following steps might help you:
- Install PyCharm (best IDE i have seen)
- Clone polarityjam repository
- open new project in PyCharm and open the folder "polarityjam" INSIDE the git repository as project
- add a conda environment as the project interpreter (file -> settings -> Project -> Project Interpreter)
- add a configuration (top right corner) to run things within the IDE

Happy developing!

# Release of PolarityJaM

## PyPi Release for PolarityJaM

perform following steps:

- increase version in pyproject.toml
- increase version in src/polarityjam/__init__.py
- increase version in album_solutions/solution.py
- check the development status in pyproject.toml is what you want it to be!
- make sure pyproject.toml version and __init__.py and solution.py are IDENTICAL!
- update the changelog
- update and build the documentation on docs branch: see /docs/requirements.txt and /docs/README.md, then run `make html` 
- commit the changes to dev branch 
- merge the "doc" branch into the dev branch to update the documentation on dev (not that it matters, but we want to keep things in sync)
- open a pull request in the browser
- wait for the actions to finish
- via broser merge pull request
- git pull local main
- tag the current commit: `git tag -a vX.X.X -m "polarityjam version X.X.X"`
- push the tag: `git push origin --tags`


to then upload to PyPi:
- checkout main 
- create new conda environment
- run `pip install --upgrade setuptools build`
- run `pip install --upgrade wheel`
- `rm -rf dist/`
- `python -m build`
- check package by: `pip install dist/polarityjam-X.X.X.tar.gz`
- `polarityjam_test`
- check the .pypirc file in the home directory if api keys changed
- twine upload `twine upload dist/*`



## PyPi Release for PolarityJaM napari plugin
- increase version in pyproject.toml
- increase version in src/polarityjam/napari_plugin/__init__.py
- check the development status in pyproject.toml is what you want it to be!
- make sure pyproject.toml version and __init__.py and solution.py are IDENTICAL!
- commit the changes with `git commit -m "bump version X.X.X" to the main branch
- tag the current commit: `git tag -a vX.X.X -m "polarityjam-napari-plugin version X.X.X"`
- push the commit: `git push`
- push the tag: `git push origin --tags`

to then upload to PyPi:
- checkout main 
- git pull
- create new conda environment
- run `pip install --upgrade setuptools build`
- run `pip install --upgrade wheel`
- `rm -rf dist/`
- `python -m build`
- check package by: `pip install dist/polarityjam_napari_plugin-X.X.X.tar.gz`
- check the .pypirc file in the home directory to enable correct API key
- twine upload `twine upload dist/*`

## Readthedocs
The PolarityJaM documentation is hosted on readthedocs (https://readthedocs.org/).
This means readthedocs uses the documentation we have in our repository to render these in the format we chose.
To make this happen we somehow must connect readthedocs to our documentation in the repository (https://github.com/polarityjam/polarityjam.git). That happened when we imported the git-project to readthedocs via "import project" and authenticated readthedocs to access the git.

Now whenever we change the documentation readthedocs notices and re-renders it and updates the web-page (https://polarityjam.readthedocs.io/en/latest/index.html).

We chose a specific branch for this purpose: "doc"

Hence, whenever you UPDATE this branch - a new documentation will be released automatically on readthedocs. 
Hence be careful what you push here it goes live immediately - maybe check your documentation on a specific branch first and then merge into the docs branch!

Make sure when you release PolarityJaM that you don't forget to include the changes in docs to the dev branch (and then via MR to the main branch)!


### alter readthedocs integration
- make sure your account for readthedocs (https://readthedocs.org/accounts/login/?next=/dashboard/) is connected to the PolarityJaM repository (e.g. you are listed as maintainer for the project)
- under project settings you can alter the project settings -> for example you can change the branch from which the documentation is build!
