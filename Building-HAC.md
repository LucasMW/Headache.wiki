
##Requirements to Build:
* C compiler
* make
* flex
* bison
* bash


$ git clone [https://github.com/LucasMW/Headache/](https://github.com/LucasMW/Headache/)

$ cd Headache

$ make

Now HAC can be called by

$ ./hac file.ha

It outputs to a.bf as default

If you wish to install hac, simple do

$ make install

and put the Headache directory in your $PATH

$ make test

If all tests were ok, it should be ok
