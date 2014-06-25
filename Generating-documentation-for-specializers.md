Signup at [Read the Docs](https://readthedocs.org/).

Follow their instructions to create a new project and add your repository.

Go to the advanced settings in your new project and enable use VirtualEnv so your package is installed during the build process.

```shell
$ pip install Sphinx
$ cd /path/to/project
$ mkdir docs
$ cd docs
$ sphinx-quickstart
$ make html
$ cd ..
$ sphinx-apidoc -o docs your_module
$ git add docs
$ git commit -m "Adding sphinx generated apidocs"
```

Add the Read the Docs Post Commit Hook to the `after-success:` section of your `.travis.yml`.

It should look something like this

```
...
after-success:
  ...
  # Post Commit Hook
  - curl -X POST http://readthedocs.org/build/you_project_name
  ...
```
