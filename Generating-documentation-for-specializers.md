1. Signup at [Read the Docs](https://readthedocs.org/).
2. Follow their instructions to import your Specializer repository.
3. Go to the advanced settings in your new project and enable use VirtualEnv so your package is installed during the build process and also add `requirements.txt` as your requirements file.
4. Add a `requirements.txt` file to your repository listing any dependencies for your project to be installed. I.e.

   ```text
   stencil_code
   numpy>=1.8.1
   -e git://github.com/ucb-sejits/ctree.git#egg=ctree
   -e git://github.com/ucb-sejits/pycl.git#egg=pycl
   ```
   You will also have to add Mock classes for the llvm module if you want Read the Docs to be able to successfully import your modules so that it can pull documentation from inline doc strings.  Add the following to your `conf.py` found in your `docs` folder.
   ```python
   # Mock llvm module for ctree
   class Mock(object):

       __all__ = []

       def __init__(self, *args, **kwargs):
           pass

       def __call__(self, *args, **kwargs):
           return Mock()

       @classmethod
       def __getattr__(cls, name):
           if name in ('__file__', '__path__'):
               return '/dev/null'
           elif name[0] == name[0].upper():
               mockType = type(name, (), {})
               mockType.__module__ = __name__
               return mockType
           else:
               return Mock()

   MOCK_MODULES = ['llvm', 'llvm.core']
   for mod_name in MOCK_MODULES:
       sys.modules[mod_name] = Mock()
   ```
5. Execute the following commands.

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

6. Add the Read the Docs Post Commit Hook to the `after-success:` section of your `.travis.yml`.  It should look something like this

   ```
   ...
   after-success:
     ...
     # Post Commit Hook
     - curl -X POST http://readthedocs.org/build/you_project_name
     ...
   ```