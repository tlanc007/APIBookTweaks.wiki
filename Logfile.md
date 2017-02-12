# Logfile/Status

### 02/11/17
* **Tweak_Explanations**: added `smart pointers` topic; added example to `=delete` topic

### 02/08/17
* Added **adapter** example

### 01/30/17
* Added **factory_extensible** example

### 01/07/17
* New topics added: **constexpr, enum class, make_unique/make_shared**

### 01/06/17
* Added **factory_simple** example
* Adjusted the `CMakelists.txt` file for the singleton test to write the output to a file and rely on ctest to compare against the approved output.
* New example **03_virtDestructor**.  This example wasn't from APIBook.com, but some of the code was given in Chapter 03.  I just fleshed it out a bit to show what happens when a base class' destructor isn't virtual.

### 01/05/17
* added **singleton** example
   * This example relies on static data in the class. This means can't redirect the output as the destructor isn't called until after main() shuts down.
   * So the test will have to redirect stdout to a file and do a file comparison.

### 01/03/17
* added **pimpl** example from chap 3.

### 01/02/17
* `README.md` on github now shows travis build status badge
* finished chap 2.

### 12/31/16
* Added cmake support
* got travis running; it is only running on the test branch
* Using **Catch** for the tests, instead of **Google Test**, because only need to have 1 header bundled to run.  Part of the goal for this repo is to have minimal dependencies.

### 12/30/16
Created APIBookTweaks repository.  So far it only contains some examples from chapter 2.