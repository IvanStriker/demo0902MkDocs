```commandline
pip install mkdocs mkdocs-material
mkdocs new ./
```
mkdocs.yml:
```yaml
site_name: Profile
nav:
  - index.md
theme:
  name: material
```
```commandline
mkdocs serve
mkdocs build
```