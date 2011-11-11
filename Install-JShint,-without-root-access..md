This document shows you how to get jshint running. Specifically, we assume that you don't have root access to your machine, so we'll be installing everything into your home directory.

Prerequisites:
 * A unix environment, with a bash shell
 * git

We'll use `~/mynix` as the installation base. The result will look like a small unix installation within this directory. We'll put any source trees under `~/trees`.

The short and sweet version: (you should be able to copy-paste this to a terminal)
```
export TREES=~/trees PREFIX=~/mynix PATH=$PATH:~/mynix/bin
mkdir -p $TREES $PREFIX

# see: http://nodejs.org/
cd $TREES
git clone https://github.com/joyent/node.git
cd node
./configure --prefix=$PREFIX && make && make install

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

Optional: If you want to run jshint from the commandline, the v8 console `d8` may be the easiest way.
```
# see: http://code.google.com/p/v8/wiki/UsingGit
cd $TREES
git clone git://github.com/v8/v8.git v8
cd v8
scons arch=x64 console=readline d8
mv d8 $PREFIX/bin
```

Alternatively, you can use the spidermonkey shell, also known as `smjs`.
```
# see: https://developer.mozilla.org/en/Introduction_to_the_JavaScript_shell
wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.13.tar.gz                                                                                               
tar -xvzf autoconf-2.13.tar.gz                                                                                                                          
cd autoconf-2.13/                                                                                                                                       
./configure --prefix=$PREFIX --program-suffix=2.13 && make && make install

hg clone http://hg.mozilla.org/mozilla-central/
cd js/src
autoconf-2.13 -m $PREFIX/share/autoconf
./configure --prefix=$PREFIX
make
```