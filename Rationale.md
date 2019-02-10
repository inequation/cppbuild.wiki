"Frustration with the build system" is not valid justification for developing Yet Another One, by my book. So why am I writing one?

1. **Portability.** I wanted something that would work with any IDE on any platform that I'm hosting the toolchain on. I usually make do with makefiles (pardon the pun), but compatibility between *GNU make* and Microsoft's *NMAKE* really limit your options to the bare basics.
2. **Same language as the codebase.** CMake's syntax, for instance, I find repulsive. *ANT* and *NANT* require Java and C# skills to maintain, respectively, drawing a fine line between the codebase substance and the build process meta. With *cppbuild*, when working on a C++ codebase, your skills would be directly transferable to the build system, and the entire force of expression of C++ is at your disposal to customise your build.
3. **Mature and extensive tooling.** Attach your favourite debugger and inspect WTF is going on with the compiler flags to your heart's content.
4. **Generated code as a first class citizen.** Not as a convoluted, heavily constrained pre-build step that emits a script in a third language, that is then executed in series, that has ordering issues... Have the build graph support the idea from the get go instead.
5. **Fun.** Programmer excuse #1. There are some pretty cool (parallel) graph processing opportunities here that I'm looking forward to.

Will it be any faster than the existing systems? Or even reliable? Heck if I know. So far, I'm just enjoying myself.