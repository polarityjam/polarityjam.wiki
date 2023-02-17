# PyPi Release polarityjam

perform following steps:

- increase version in setup.cfg
- increase version in src/polarityjam/__init__.py
- make sure setup.cfg version and __init__.py are IDENTICAL!
- commit the changes to dev branch 
- open a pull request in the browser
- tag the current commit: `git tag -a v0.1.1 -m "polarityjam version 0.1.1"`
- push the tag: `git push origin --tags`
- via broser merge pull request
- check pipeline status