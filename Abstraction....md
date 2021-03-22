The implementation process was going well. Features added every day, no big trouble so far. Couple aperture/speed was almost correct, at least within the tolerances at this stage of the project. But I want more, I want unit tests, like I want in my project at work.
What are unit tests for embeded projects? This is something I need to discover.
After some researches, I found out that platformio provides a framework for unit tests, that could possibly run on native platform or on dedicated board.

The native platform has the advantage to be launched with CI tools. But, there is a but, must not use board specific libraries, for obvious reasons.
The dedicated board platform will in the other hand (the first hand was about native plateform...) be launched on the board with the help of a setup and a loop functions.

It seems then necessary to decouple the elements that uses platform functions to those implemented with standard C/C++. Here comes the abstraction. For example, the BH1750 sensor will not be injected into the standard components, replaced by an 'interface' (a pure abstract class). A wrapper implement this 'interface' and map the BH1750 lib. The wrapper will be known by the 'Arduino' part only. The library component part could use a mock implementation of this 'interface' for the unit tests.

Example to be provided.