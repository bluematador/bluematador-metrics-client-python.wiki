Welcome to the bluematador-metrics-client-python wiki!

Here's how to release future updates to the client:

1. Make code changes and merge to master.
2. Create a github release for the version. Use semantic versioning.
3. Update version number in setup.py
4. Update download_url in setup.py to point to the link for the tar.gz download for the release
5. Update install_requires in setup.py with any new packages installed
6. Build the release for pypi. `python setup.py sdist`
7. Release to pypi (you may have to install twine to do it `pip install twine`). `twine upload dist/*`
8. The username and password for pypi are in the Shared Engineering folder in Lastpass
9. Commit your changes and push to master.