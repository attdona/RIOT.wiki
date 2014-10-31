# RIOT experiments

My current development effort is dedicated to port RIOT on msp430-gcc ti-redhat version 4.9.x.

the configure command for gcc:

    ../configure --target=$TARGET --prefix="$PREFIX" --program-prefix=msp430- --enable-languages=c --disable-nls --disable-newlib-io-float --enable-newlib-nano-malloc

Some useful links to start:

[gcc compile](http://simplyembedded.org/lesson2)

[gcc optimization](http://people.redhat.com/~dj/msp430/size-optimizations.html)


