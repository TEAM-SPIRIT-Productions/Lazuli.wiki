## Aim
Lazuli v2 already had some deviations from SwordieDB, to improve re-usability of components, but we feel like it's still no where near good enough.

One of the issues Lazuli faces is the bloated requirements file, which contains libraries that are not used by the end-user. In Lazuli v3, we will maintain separate virtual environments and requirements for deployment, and for end-users.

The other issue is with Python (and dependency) version changes. While Lazuli v2 works fine for Python v3.6+, it's starting to see its age. Users that require older versions of Python are welcome to continue using Lazuli v2, but we're going to target Python v3.10 and up for Lazuli v3. This will allow us to make use of newer versions of our dependencies, and reduce the number of vulnerabilities moving forward.

## Users
No action is needed other than re-creation of the virtual environment. This is due to the numerous changes in dependencies.

Simply delete your current `venv` folder, and re-create the virtual environment (see [wiki](https://github.com/TEAM-SPIRIT-Productions/Lazuli/wiki/Technical-Details) for how to generate `venv`).

*Note: Documentation for Lazuli v2 will still be available on the `gh-pages` branch, for posterity.*

## Contributors
Here are the tasks to be completed in the migration process:

- [x] Remove distribution- and documentation-related dependencies from end-user's requirements file
- [x] Run unit tests for BOTH virtual environments (to check for dependency-related issues)
- [x] Create separate requirements file for contributors
- [x] Change documentation library from `Portray` to `pdoc`
- [x] Reformat docstrings in `__init__` to follow Google style
- [x] Reformat docstrings in `account` to follow Google style
- [x] Reformat docstrings in `character` to follow Google style
- [x] Reformat docstrings in `database` to follow Google style
- [ ] Reformat docstrings in `inventory` to follow Google style
- [x] Reformat docstrings in `utility` to follow Google style
- [ ] Replace the `JOBS` dictionary in `__init__` module with the SpiritSuite YAML document
- [ ] Run unit tests for BOTH virtual environments (to check for YAML-related issues)
- [ ] Add type hints for `account`
- [ ] Add type hints for `character`
- [ ] Add type hints for `database`
- [ ] Add type hints for `inventory`
- [ ] Add type hints for `utility`
- [ ] Rewrite build script
- [ ] Merge `pdoc` branch with `main`
- [ ] Test CI workflow on GitHub
- [ ] Publish to PyPi