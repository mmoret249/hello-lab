# hello-lab

A small C++ program that prints "Hello, World" in seven languages. It was created for the CS3310 source control lab to demonstrate building a project's history one commit at a time.

## Requirements

- A C++17 compiler (`g++` or `clang++`)
- A terminal and font that support UTF-8 (required for Greek, Japanese, and Chinese characters)

## Build and Run

g++ -std=c++17 -Wall -o hello hello.cpp
./hello

## Output

The program prints "Hello, World" in English, Spanish, French, German, Greek, Japanese, and Chinese.

If the Greek, Japanese, or Chinese lines display as ? or boxes, switch your terminal to UTF-8 and use a font that includes those characters.

## Project Layout

File | Purpose
--- | ---
hello.cpp | Program source
.gitignore | Keeps compiled output (hello, *.exe, *.o) out of the repository
README.md | This file

## Author

Created for CS3310 Application Security Practices.
@mmoret249
