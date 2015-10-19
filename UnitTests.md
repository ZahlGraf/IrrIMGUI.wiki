# IrrIMGUI Unit Test Environment

## Introduction

With Version 0.3 the IrrIMGUI library introduced Unit-Test support. On the one hand this should help to keep the IrrIMGUI library stable, also when further features are released and on the other hand it should help developers to test projects using IrrIMGUI. 

Basically for almost every public function and class there is now a Unit Test in IrrIMGUI available. All these tests are implemented in a way, that they just call public functions and check the expected behaviour. This has the advantage, that a developer can change and refactor the implementation behind this public interface without breaking the unit test, as long as the behaviour, visible from outside, is the same.
Nevertheless for very complex classes this comes along with the disadvantage, that the Unit Tests cannot check every aspect of the internal functionality. 

For example the Unit Tests of the IIMGUIHandle class are not checking, if it really passes GUI data for drawing to the graphic hardware, because this is something you cannot see easily from outside. However it checks, if the IMGUI Handle updates the GUI variables like time, mouse and keyboard states. It is somehow a trade-off between complexity, software security and rigidity. 

Version 0.3 and above also helps developers to test their applications using IrrIMGUI as library. You can use dependency injection to inject your own Handle class as Stub- or Mock-Implementation for test purposes. This should work with every Mocking- and Unit-Test framework. But when you are also using CppUTest, IrrIMGUI delivers a IMGUI-Handle Mock for you, that can be used out of the box. 

Furthermore the IrrIMGUI library has some tools available to help you testing: For example a very simple and easy to use memory leak detection (Visual Studio Debug Builds only - for other compilers the class has no functionality, but it will not break compiling).

## Setup of CppUTest

IrrIMGUI uses the CppUTest framework for Unit Testing and Mocking. Maybe this is not the most complex and fancy Unit Test and Mocking framework, but it is quite stable and it works on many systems. When you want to compile the IrrIMGUI Unit Tests, please follow these steps:

1. Download CppUTest from GitHub: [http://cpputest.github.io/](http://cpputest.github.io/)

1. Build it as static library with CMake

1. **Attention:** Do not enable the Memory Leak Detection of CppUTest, when you want to use IrrIMGUI as library, since the Memory Leak Detection of CppUTest will show you [false negatives](https://en.wikipedia.org/wiki/False_positives_and_false_negatives#False_negative_error) since it cannot track correctly the memory allocation and deallocation across library boundaries. For Memory Leak Detection, please use the build in `IrrIMGUI::Tools::CBasicMemoryLeakDetection` class on Win32 or the tool [Valgrind](http://valgrind.org/) on Linux (available on many distributions). 

1. Enable the option `IRRIMGUI_BUILD_UNITTESTS` inside the IrrIMGUI CMake system and press "Configure". You will see three error messages, since the path to CppUTests is not set correctly.

1. Add the paths to the CppUTest includes and libraries inside the IrrIMGUI CMake system

1. After building IrrIMGUI, run the unit tests from `<install-directory>/tests/UnitTests/`

**Attention:** When you build your own unit tests with CppUTests using this configuration, please take care to define the symbol `CPPUTEST_USE_MEM_LEAK_DETECTION=0` to disable the Memory Leak Detection on the CppUTest headers. Otherwise you will get link-errors since the Memory Leak Detection functions are not contained inside the CppUTest libraries. 

## An Unit Test Example

## Using the IMGUI Handle Mock

### Enable and Disable the Mock

### Expect a call to a function

### Enable or Disable IMGUI function calls

## Using Injection

## Using the Win32 Memory Leak Detection


