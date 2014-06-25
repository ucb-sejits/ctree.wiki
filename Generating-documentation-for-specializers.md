This is a tutorial on how to set up sphinx generated documentation for specializers hosted by Github pages.

```shell
pip install sphinx
git clone git@github.com:ucb-sejits/stencil_code.git doc
cd doc
git checkout -b gh-pages
rm -rf *
git commit -am "Cleaning gh-pages branch"
cd ../
sphinx-apidoc -o doc stencil_code
cd doc
sphinx-quickstart
# ...
make html
cp -r _build/html .
touch .nojekyll
git add -A .
git commit -m "Initial sphinx apidoc commit"
git push origin gh-pages
```
