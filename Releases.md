Release checklist
---
_This is a draft._

- update your tools: `pip install -U twine wheel` (others?)
- open a PR
- changelog update
- version file update (`version.py` file)
- merge 
- tag the release (e.g. `git tag -s -a v0.8.1 -m "version 0.8.1"`)
- push the tag (`git push origin --tags`)
- build source distribution: `python setup.py sdist`
- build wheels: `python setup.py bdist_wheel`
- upload: `twine upload dist/pubs-<new versions>*.tar.gz`