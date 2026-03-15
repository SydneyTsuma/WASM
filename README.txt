C to WebAssembly Initialization Guide 
This project demonstrates the powerful Cross Platform Compatibility Using Wasm, allowing a single C program to be compiled into a Wasm binary that runs seamlessly across web browsers and Node.js environments.
## Cross Platform Compatibility Using Wasm
Here we get to see how a C program can be compiled to a Wasm binary, showing seamless compatibility between web-browsers and Node.js environments. One piece of code, infinite possibilities!

## Initialization and Activation Scripts
To get started, you must set up and activate the Emscripten SDK (emsdk).

1. Activate the SDK In your terminal, navigate to your emsdk folder and run:
Run the following command in your terminal within the emsdk directory:

Bash
./emsdk activate latest
2. Set Your Environment > 
Note: Do not forget to activate the latest SDK for the current user in your terminal (Check your current file location before running this!):

Bash
source ./emsdk_env.sh
3. Pro Tip: Save Time! If you want to avoid executing source ./emsdk_env.sh every time you open a new terminal, you can follow the instructions given by the emsdk activate command above to add this command to your startup scripts (like your .bashrc or .zshrc).

For more detailed info, visit the Emscripten Getting Started page for activation and deployment scripts.

## Step-by-Step Implementation
The Source Code (hello_world.c)
Create a simple C file to test the magic:

C
#include <stdio.h>

int main() {
    printf("Hello World from C compiled to Wasm!\n");
    return 0;
}
Run it in your Web Browser
To see your C code live on a webpage, compile it with an HTML wrapper:

Bash
emcc hello_world.c -o hello_world.html
What happens? Open hello_world.html in any browser. It uses a JavaScript "glue" file to load the Wasm binary and display the result.

Run it in Node.js
To run that same logic in your terminal or on a server:

Bash
emcc hello_world.c -o hello_world.js
The Output: Run it using Node:

Bash
node hello_world.js
Result: Hello World from C compiled to Wasm!

## Why use Wasm?
Native Speed: Run heavy tasks in the browser that JavaScript alone might struggle with.

Platform Neutral: The .wasm binary doesn't care if you are on Windows, Mac, or Linux, or if you use an Intel or ARM chip.

Secure: It runs in a safe "sandbox," keeping your system protected while giving you high performance.

Made with Love