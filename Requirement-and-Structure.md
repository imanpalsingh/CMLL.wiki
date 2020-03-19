# Requirements

The CMLL library doesn't has a list of requirements. However, the few requirements are

1. A C++ compiler with support for C++17 atleast
2. Multi threading support (for upcoming version 1.0)

# Structure
CMLL's structure is organised into not just different folders but also to different namespaces. These folders and namespaces follow a hierarchy and are organised to form strong coupling and cohesion of the modules.

## The namespace hierarchy
All CMLL modules are scoped under the 'cmll' namespace i.e. each module has a trailing 'cmll::' for the module to be accessed.Sub modules are again scoped inside their parent namespace for example to create a diagonal matrix the namespaces follow `` cmll::matrix::create_diagonal(N,N,10) ``. The module wise documentation is available [here](#)

Currently created hierarchy is
```
cmll
->|<class>::DataHandler

->|::linear
->|->|<class>::LinearRegression
->|->|<class>::LogisticRegression

->|::matrix

->|::array

->|::out

->|::csv

->|::data

->|::functions
```

## File organisation

The modules are distributed among folders inside the CMLL root directory

```
cmll
->|Data
->|Linear
->|Numerical
->|utils

```