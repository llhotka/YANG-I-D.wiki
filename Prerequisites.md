Software Prerequisites
======================

The environment provided by YANG-I-D was designed for Unix-like
operating systems and tested on OS X and Linux. Contributions with
instructions or patches for other operating systems (Windows) are
welcome.

Apart from the standard Mac/Linux system software (_GNU make_ and
_bash_), the following software packages have to be available:

* [Libxml2 suite](http://xmlsoft.org/), in particular _xmllint_ and
  _xsltproc_.
* [pyang](https://code.google.com/p/pyang/)
* [xml2rfc](http://xml2rfc.ietf.org/)

These Java tools are also recommended although not strictly necessary:

* [Jing](http://www.thaiopensource.com/relaxng/jing.html) – if you
  don't have it, remove the `-j` option in the `validate` target's
  action, and _xmllint_ will be used instead.
* [Trang](http://www.thaiopensource.com/relaxng/trang.html) – needed
  only for the `rnc` target.
