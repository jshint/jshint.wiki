This document shows you how to get jshint running. Specifically, we assume that you don't have root access to your machine, so we'll be installing everything into your home directory.

Prerequisites:
 * A unix environment, with a bash shell
 * git

We'll use `~/mynix` as the installation base. The result will look like a small unix installation within this directory. We'll put any source trees under `~/trees`.

The short and sweet version: (you should be able to copy-paste this to a terminal)
```
export MYNIX=~/mynix TREES=~/trees PREFIX=$MYNIX PATH=$PATH:$PREFIX/bin
mkdir -p $MYNIX $TREES

# see: http://nodejs.org/
cd $TREES
git clone https://github.com/joyent/node.git
cd node
./configure --prefix=$MYNIX && make && make install

# see: http://visionmedia.github.com/expresso/
cd $TREES
git clone https://github.com/visionmedia/expresso.git --recursive
cd expresso
make install

# see: https://github.com/jshint/jshint
cd $TREES
git clone https://github.com/jshint/jshint.git
cd jshint/
expresso tests/*.js
```