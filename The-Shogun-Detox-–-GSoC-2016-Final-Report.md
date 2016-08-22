##The Shogun Detox – GSoC 2016 Final Report
####Name: Pan Deng
####Organization: Shogun

###Synopsis
As a powerful machine learning toolkit, Shogun was achieved by the efforts of many developers. However, this also implicates the trouble with Shogun: some parts of the codes are outdated, or less optimized, and codes between modules are not unified. The problems dampen the developers’ experience with Shogun, and can lead to the obstruction for further implementations. Thus, my project was focusing on clean-up and refactoring the codes of Shogun. I focused on the two important modules of Shogun – linear algebra library (refer as `linalg` library below) as the computational core for machine learning libraries, and serialization framework, for the fast and easy serialization of Shogun data. 

### Table of Contents
- [Refactor linear algebra library](#refactor-linear-algebra-library)
- [Refactor serialization framework](#refactor-serialization-framework)
- [Add cookbooks for Shogun](#add-cookbooks-for-Shogun)
- [Other contributions](#other-contributions)
- [Appendix: timeline](#appendix:-timeline)

### Refactor linear algebra library

### Refactor serialization framework

### Add cookbooks for Shogun

### Other contributions

### Appendix: timeline

**Week1: May 23rd – May 29th**
- Download and installation of `Cereal` serialization library to Shogun.
-	The prototype of new  `linalg` library witwh CPU dot method on vectors.
-	Cookbooks: hierarchical clustering and quadratic discriminant analysis.

**Week2: May 30th – Jun 5th**
-	`SGVector` dot operation with CPU `Eigen3` library and GPU `ViennaCL` library.
-	Added singleton for `Linalg` class in `init.h` and `init.cpp`.
-	Cookbooks: multiclass logistic regression and multiclass linear machine.

**Week3: Jun 6th – Jun 12th**
-	`SGVector` sum operation with CPU `Eigen3` library and GPU `ViennaCL` library.
-	Benchmark of new `linalg` methods.
-	Cookbooks: ecoc and CARTree.

**Week4: Jun 13th – Jun 19th**  
-	Integrated CPU and GPU vector data structure in `SGVector` class and GPU data storage modules.
-	Cookbooks: shareboost, relaxed tree and kmeans.

**Week5: Jun 20th – Jun 26th**
-	Finished new `linalg` method implementation modules with vector dot method with `Eigen3` and `ViennaCL` library.
-	Cookbooks: Gaussian process classifier. CHAIDTree.
-	Cookbook: split classifiers into binary and multi-class.

**Week6: Jun 27th  - Jul 3rd**
-	Finished  `to_gpu` and `from_gpu` methods with `VienaCL` library.
-	Doxygens of new `linalg` library
-	Refactored linalg vector `add`, `mean`, `sum`, `max`, `range_fill`, `scale` methods 
-	Cookbooks: Multi-class linear discriminant analysis classifier.

**Week7: Jul 4th – Jul 10th**
-	Unit-tests of new `linalg` library.
-	Integrated `SGMatrix` to the new `linalg` library.

**Week8: Jul 11th – Jul 17th**  
-	Checked the current parameter serialization framework and the newly added tags framework. 
-	Serialization of class `SGVector` with `Cereal` library.
-	Serialization of class `Any` with `Cereal` library.

**Week9: Jul 18th – Jul 24th** 
-	Finished `add` and `colwise sum`/`rowwise sum`/ `sum` methods working with `SGVector` and `SGMatrix` to the new `linalg` library.
-	Serialization of class `SGObject` with `Cereal` library.

**Week10: Jul 25th – Jul 31st** 
-	Had SGObejct-Any-SGVector-SGReference data serialization working at local
-	Finished `inplace add` and `mean` methods working with `SGVector` and `SGMatrix` to the new `linalg` library.

**Week11: Aug 1st – Aug 7th**
-	Had SGObejct-Any-SGVector-SGReference data serialization working on travis
-	Added unit-tests for serialization
-	Merged `block sum`, `scale`, `set_const` and `range_fill` methods working with `SGVector` and `SGMatrix` to the new `linalg` library.

**Week12: Aug 8th – Aug 14th** 
-	Added `SGMatrix` serialization methods
-	READMEs for `linalg` library and serialization framework
-	Cookbooks: `CHAIDtress` and `CARTree` revisit.

**Week13: Aug 15th – Aug 23th**
-	Peer review: code and README of `Any`/`Tag` framework and plugin module
-	GSoC16 summary


