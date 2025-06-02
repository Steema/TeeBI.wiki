# WARNING: DEPRECATED FEATURE

---

## Instructions to enable R and Python support

TeeBI includes several units that implement "algorithms" (statistical and machine-learning) using the R Language and Python Scikit-Learn runtimes.

These units are located in the [Sources\Algorithms](https://github.com/Steema/BI/tree/master/src/delphi/Algorithms) folder.

### Steps for R Language

* Install R Language runtime.

  Download the runtime for Windows (32bit and 64bit) from [this link](https://cran.r-project.org/bin/windows/base)

* Install opaR library for Delphi.

  opaR for Delphi library enables native access to R language runtime dlls.

  Download opaR from [this link](https://github.com/SigmaSciences/opaR)

  - opaR depends on two additional libraries that should also downloaded:

    [Spring4D](https://bitbucket.org/sglienke/spring4d)

    [Generics.Tuples](https://github.com/malcolmgroves/generics.tuples)

* Setup paths in the IDE

  The easiest way is to open the IDE "Tools->Options" dialog and add the following paths to Delphi->Library->Search paths (for both 32bit and 64bit platforms)

  - ... TeeBI\Sources\Algorithms
  - ... opaR\Src
  - ... opaR\Src\Devices
  - ... Spring4D\Source\Base
  - ... Spring4D\Source\Base\Collections
  - ... generics.tuples\src


### Steps for Python and Scikit-Learn

TeeBI provides native access to Python runtime by using the [Python4Delphi library](https://github.com/pyscripter/python4delphi)

This library is embedded in TeeBI so its not necessary to download it.

The unit containing Python4Delphi classes is [BI.Plugins.Python.Engine.pas](https://github.com/Steema/BI/blob/master/src/delphi/Algorithms/BI.Plugins.Python.Engine.pas)

Python and Scikit-Learn runtimes can be downloaded and installed from their main websites:

* [Python.org](https://www.python.org/)
* [Scikit-Learn](http://scikit-learn.org/)

Or, for an easier installation, you can download the "Pandas" library that includes both and much more:

* [Pandas](http://pandas.pydata.org/)


### Example Projects

Demos showing TeeBI Algorithms classes usage are located at "Demos\Algorithms" folder.

