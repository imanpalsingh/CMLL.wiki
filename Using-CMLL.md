# The STORAGE type
In CMLL the vector of vectors of double are used. To constantly avoid using the notation a ``typedef std::vector<std::vector> double STORAGE`` is defined under ``cmll::data`` namespace. All the internal functions and members of classes (Except for some exceptional cases) use this type definition. It is recommended to use this definition while creating your own datasets. However you don't have to worry about even defining it if you use auto initializer. The ```cmll::csv::read()``` will automatically convert all your datasets (non binary format) into a STORAGE element that can be used with all the functions inside the cmll scope.

<br>
> ### The rest of the wiki which includes the Documentation section will be created when enough modules of the library are done.
