Release checklist
---
_This is a draft._

- open a PR
- changelog update
- version file update
- merge
- tag the release
- `python setup.py sdist`
- `twine upload dist/pubs-<new versions>.tar.gz`