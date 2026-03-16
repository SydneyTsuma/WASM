## C to WebAssembly (Wasm) Initialization Guide

This project demonstrates the powerful Cross Platform Compatibility Using Wasm, allowing a single C program to be compiled into a Wasm binary that runs seamlessly across web browsers and Node.js environments.



### 1\. Initialization and Activation Scripts

To get started, you must set up and activate the Emscripten SDK (emsdk).



#### Step 1: Activate the SDK

Run the following command in your terminal within the emsdk directory:



**Bash**

./emsdk activate latest



#### Step 2: Set Environment Variables



Important: Do not forget to activate the latest SDK for the current user in your terminal. Check your current file location before executing:



**Bash**

source ./emsdk\_env.sh



#### Step 3: Permanent Setup (Optional)

If you want to avoid executing source ./emsdk\_env.sh every time you open a new terminal, you can follow the instructions given by the emsdk activate command above to add this command to your startup scripts (e.g., your .bashrc or .zshrc file).



For more info, visit Emscripten Downloads for detailed activation and deployment scripts.



### 2\. Project Implementation

Here we get to see how a C program can be compiled to a Wasm binary, showing compatibility between web-browsers and Node.js environments.



The Source Code (hello\_world.c)

C

\#include <stdio.h>



int main() {

&#x20;   printf("Hello World from C compiled to Wasm!\\n");

&#x20;   return 0;

}

**Implementation for Web Browsers**

Compile the code to generate an HTML wrapper and the Wasm binary:



**Bash**

emcc hello\_world.c -o hello\_world.html

Result: Open hello\_world.html in a browser to see the output executed at near-native speed.



**Implementation for Node.js**

Compile the code specifically for a backend environment:



**Bash**

emcc hello\_world.c -o hello\_world.js

Execution: ```bash

node hello\_world.js



Node.js Output: Hello World from C compiled to Wasm!



#### 3\. Why This Matters

Platform Neutral: The generated .wasm binary is independent of the underlying operating system and processor architecture.



WASI: Enables secure interaction with system resources (like the terminal) in Node.js via the WebAssembly System Interface.



High Performance: Brings the power of C/C++ to the web without the overhead of traditional plugin installations.



***Made with Love***

