This documents the recommended procedure for creating a new release of dbcollection. Each of the following steps should be executed in order:

1. Create branch for release, and check out to this branch.
2. Increment the version number. This is currently located in three places:
    - `setup.py`
    - `dbcollection/__init__.py`
    - `docs/source/conf.py`
3. Install for local development (with new version number), and run tests:
    ```python
    python setup.py develop
    tox
    ```
4. Test that it installs with `pip`.
5. Push branch to GitHub and confirm TravisCI test pass.
6. Merge into master.
7. Tag release:
    ```
    git tag -a <version_number> -m <release_message>
    ```

8. Push tag to GitHub:
    ```
    git push --tags
    ```
9. Release on PyPI:
    ```
    python setup.py sdist upload
    python setup.py bdist_wheel upload
    ```
10. Release on Anaconda for all platforms:

    ```
    conda build --python=<2.7, 3.4, 3.5, 3.6> conda-recipe/
    conda convert -p all <*.tar.bz2> -o outputdir/
    anaconda upload outputdir/<linux-32, osx-64,win-32,win-64/*>
    ```


