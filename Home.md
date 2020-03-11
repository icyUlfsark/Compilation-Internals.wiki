# Welcome to the Compilation-Internals wiki where we will examine the compilation process!

Compiling an executable happens in 4 steps as seen below: Preprocessing, Compilation, Assembly, and Linking.
The image below shows the flow between each stage as well as the files that are produced.

<img src="http://www.binaryupdates.com/wp-content/uploads/c-code-compilation-process.jpg" width="600">

## Preprocessing

Preprocessing can be thought of as simple text substitution. It is a little more complicated than that, but in our example main.c code, the preprocessing step is going to expand our #define macros and #include directives. 

run `$ gcc -E -P main.c` to see the preprocessor leave only c code in the source file.



