# Installation with OS X and Anaconda
```
brew tap homebrew/versions
brew install llvm33
```
edit `~/.ctree.cfg` to have
```
[c]
CC = clang-3.3
CFLAGS = -O3 -stdlib=libstdc++ -mmacosx-version-min=10.6

[opencl]
CC = clang-3.3
CFLAGS = -O3 -stdlib=libstdc++ -mmacosx-version-min=10.6
```
and finally
```
conda install llvm llvmpy nose numpy
git clone https://github.com/ucb-sejits/ctree.git
cd ctree
pip install -r requirements.txt
python setup.py install
nosetests
```