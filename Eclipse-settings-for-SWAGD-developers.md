## Eclipse compiler warning / error settings

In Eclipse, navigate to Window -> Preferences -> Java -> Compiler -> Errors/Warnings and set all options to "Warning" __except__ for the following:

* _Access to a non-acessible member of an enclosing type (Ignore)_
* _Non-externalized strings (missing/unused $NON-NLS$ tag) (Ignore)_
* _Boxing and unboxing conversions (Ignore)_
* _'switch' case fall-through (Ignore)_
* _Forbidden reference (acess rules) (_ __Error__ _)_
* _Include 'assert' in null analysis (Unchecked)_\
* _Enable annotation-based null analysis (Unchecked)_