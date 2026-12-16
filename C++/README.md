[<img src="https://user-images.githubusercontent.com/7102064/159596159-ab163149-c28e-4471-95e4-a2bcef1ef37e.png" />](https://en.cppreference.com/w/cpp)


💡 Linting
----------

* [Clang-Tidy](https://clang.llvm.org/extra/clang-tidy/) - llvm


🚧 Safety
---------

* [A brief introduction to C++’s model for type- and resource-safety](https://stroustrup.com/resource-model.pdf) - stroustrup et al
* [Type-and-resource safety in modern C++](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2410r0.pdf) - stroustrup
* [Guidelines Support Library](https://github.com/microsoft/GSL) - microsoft


📋 Standard
-----------

| [standard](https://en.cppreference.com/w/cpp/compiler_support.html) | yyyy-mm-dd (doc no.) | [g++](https://gcc.gnu.org/projects/cxx-status.html) | [clang++](https://clang.llvm.org/cxx_status.html) | [vc++](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance)
|-----------------------------------------------------------------------------|----------------------|-----------------------------|-----------------|-----
| [C++98](https://open-std.org/jtc1/sc22/wg21/docs/wp/pdf/nov97-2/)           | 1997-11-25 (n1146)   | < 6.1 <sup>default</sup>    |                 | VS 6.0 <sup>partial</sup>
| [C++03](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1804.pdf) | 2005-04-27 (n1804)   | < 6.1 <sup>default</sup>    |
| [C++11](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3337.pdf) | 2012-01-16 (n3337)   | 4.8.1                       | 3.3; 3.6 <sup>stdlib</sup> | VS 2015
| [C++14](https://wg21.link/n4140)                                            | 2014-10-07 (n4140)   | 5.0; 6.1 <sup>default</sup> | 3.4; 3.7 <sup>stdlib</sup> | VS 2015u2
| [C++17](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4659.pdf) | 2017-03-21 (n4659)   | 9.1; 11 <sup>default</sup>  | 5.0; 16 <sup>default</sup> | VS 2017 15.7; VS 2019 16.8 <sup>defect reports</sup>; VS 2022 17.1<sup>dr</sup>
| [C++20](https://isocpp.org/files/papers/N4860.pdf)                          | 2020-03-31 (n4860)   | <sup>experimental</sup>     | 19 <sup>mostly</sup> | VS 2019 16.10; VS 2022 17 <sup>defect reports</sup>
| [C++23](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/n4950.pdf)     | 2023-05-10 (n4950)   | <sup>experimental</sup>     | <sup>partial</sup> | <sup>partial</sup>


💈 Styling
---------

* [C++ Coding Conventions](http://web.archive.org/web/20160815171442id_/http://www.c-xx.com/ccc/ccc.php) - c-xx.com
* [C++ Core Guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) - iso
* [Coding Guidelines](https://github.com/qbittorrent/qBittorrent/blob/master/CODING_GUIDELINES.md) - qbittorrent
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) - google
* [LLVM Coding Standards](https://llvm.org/docs/CodingStandards.html)
* [PPP Style Guide](https://www.stroustrup.com/Programming/PPP-style.pdf) - stroustrup
* [Rule of N](https://accu.org/journals/overload/22/120/alday_1896/) - alday


✔️ Testing
----------

* [CppUnit](https://freedesktop.org/wiki/Software/cppunit/) - freedesktop
* [CppUnit Cookbook](https://web.archive.org/web/20221006004935id_/https://cppunit.sourceforge.net/doc/cvs/cppunit_cookbook.html)
* [CppUTest](http://cpputest.github.io/) - based on cppunit lite
* [GoogleTest](https://google.github.io/googletest/) - google


🔧 Tuning
---------

* [Agner Fog](https://www.agner.org/optimize)
  - [Optimizing software in C++](https://www.agner.org/optimize/optimizing_cpp.pdf) (pdf)
  - [Calling conventions](https://www.agner.org/optimize/calling_conventions.pdf) (pdf)
* [Performance Ninja](https://github.com/dendibakh/perf-ninja) (class)  
  [Performance Analysis and Tuning on Modern CPUs](https://github.com/dendibakh/perf-book/releases/download/2.0_release/PerformanceAnalysisAndTuningOnModernCPUs_SecondEdition.pdf) (book)


🎓 Tutorial
-----------

* [C++ Language Tutorial](https://cplusplus.com/doc/tutorial/) - cplusplus.com ([older C++98 tutorial](https://cplusplus.com/doc/oldtutorial/))
* [C++ Tutorial](https://www.cprogramming.com/tutorial/c++-tutorial.html) - cprogramming.com
* [C++ Programming](https://en.wikibooks.org/wiki/C%2B%2B_Programming) - wikibooks.org
* [An Introduction to the Imperative Part of C++](http://www.doc.ic.ac.uk/~wjk/C++Intro/) - miller
* [The GNU C++ Library](https://gcc.gnu.org/onlinedocs/libstdc++/) - gnu.org
* A Tour of C++, Bjarne Stroustrup
  - [Part 1: The Basics](https://isocpp.org/images/uploads/2-Tour-Basics.pdf)
  - [Part 2: Abstraction Mechanisms](https://isocpp.org/images/uploads/3-Tour-Abstr.pdf)
  - [Part 3: Containers and Algorithms](https://isocpp.org/files/papers/4-Tour-Algo-draft.pdf)
  - [Part 4: Concurrency and Utilities](https://isocpp.org/files/papers/5-Tour-Util.pdf)
* [Tier One: C++ Beginner's Guide](http://web.archive.org/web/20091009091720/http://msdn.microsoft.com/en-us/beginner/cc305129.aspx) (2008)
  - [Chapter 1: C++ Fundamentals](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH01.pdf)
  - [Chapter 2: Introducing Data Types and Operators](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH02.pdf)
  - [Chapter 3: Program Control Statements](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH03.pdf)
  - [Chapter 4: Arrays, Strings, and Pointers](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH04.pdf)
  - [Chapter 5: Introducing Functions](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH05.pdf)
  - [Chapter 6: A Closer Look at Functions](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH06.pdf)
  - [Chapter 7: More Data Types and Operators](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH07.pdf)
  - [Chapter 8: Classes and Objects](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH08.pdf)
  - [Chapter 9: A Closer Look at Classes](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH09.pdf)
  - [Chapter 10: Inheritance, Virtual Functions, and Polymorphism](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH10.pdf)
  - [Chapter 11: The C++ I/O System](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH11.pdf)
  - [Chapter 12: Exceptions, Templates, and Other Advanced Topics](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/C%2B%2B%20Beginner%27s%20Guide%20CH12.pdf)
  - [Answers to Mastery Checks](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/ANSWERS.pdf)
  - [Appendix A: The Preprocessor](http://web.archive.org/web/20121021015313id_/http://download.microsoft.com/download/d/b/b/dbb6dfc2-4d18-44c7-8402-cc546c9203a6/APPENDIXA.pdf)
* Programming: Principles and Practice using C++, Bjarne Stroustrup
  - [Preface](https://www.stroustrup.com/Programming/PPP2_Preface.pdf)
  - [Customizing Input and Output](https://www.stroustrup.com/PPP2e_Ch11.pdf)
  - [A Display Model](https://www.stroustrup.com/PPP3_Ch10-Display.pdf)
  - [Vectors and Arrays](https://www.stroustrup.com/Programming/PPP2_Ch18.pdf)
  - [Ideals and History](https://www.stroustrup.com/PPP2e_Ch22.pdf)
  - [Text Manipulation](https://www.stroustrup.com/PPP2e_Ch23.pdf)
  - [Numerics](https://www.stroustrup.com/PPP2e_Ch24.pdf)
  - [Embedded Systems Programming](https://www.stroustrup.com/PPP2e_Ch25.pdf)
  - [Testing](https://www.stroustrup.com/PPP2e_Ch26.pdf)
  - [The C Programming Language](https://www.stroustrup.com/PPP2e_Ch27.pdf)
  - [Glossary](https://www.stroustrup.com/PPP2e_Glossary.pdf)
  - [Slides](https://www.stroustrup.com/PPP3_slides.html)
* Scott Meyers
  - [Effective C++](https://ptgmedia.pearsoncmg.com/images/9780321334879/samplepages/0321334876.pdf) - preview, 3rd ed.
  - [Effective C++ Digital Collection](https://api.pageplace.de/preview/DT0400.9780132979191_A23601363/preview-9780132979191_A23601363.pdf) - preview
  - [More Effective C++](https://api.pageplace.de/preview/DT0400.9780321515810_A23551820/preview-9780321515810_A23551820.pdf) - preview
  - [Effective STL](https://ptgmedia.pearsoncmg.com/images/9780201749625/samplepages/0201749629.pdf) - preview
  - [Effective C++ in an Embedded Environment](https://www.artima.com/samples/effCppEmbNotesSample.pdf) - notes sample
  - [Overview of the New C++ (C++11/14)](https://www.artima.com/samples/cpp11-14NotesSample.pdf) - notes sample
  
