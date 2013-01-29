Particularly these two technologies were rejected due to:

* multiple classloaders machinery, which we weren’t ready to take (i.e. we are happy with the single class loader);

* maintenance efforts - we need to maintain descriptors and run additional build steps;

* overwhelming and learning curve.

No need in partial hot redeploy (it is dangerous to do it at production). 

Just google “OSGI pain“ and you'll find the most of arguments.