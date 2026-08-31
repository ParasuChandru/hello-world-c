# Hello World in C

A simple "Hello World" program written in the C programming language.

## Description

This repository contains a basic C program that prints "Hello, World!" to the console. It demonstrates the fundamental structure of a C program.

## Files

- `hello_world.c` - The main C source code file

## Code

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

## How to Compile and Run

### On Linux/macOS:
```bash
gcc hello_world.c -o hello_world
./hello_world
```

### On Windows (with MinGW or similar):
```bash
gcc hello_world.c -o hello_world.exe
hello_world.exe
```

## Expected Output
```
Hello, World!
```

## What This Program Demonstrates

1. Including standard libraries (`stdio.h`)
2. The `main()` function as the program entry point
3. Using `printf()` for output
4. Proper program structure and return values

## License
This project is open source and available for educational purposes.