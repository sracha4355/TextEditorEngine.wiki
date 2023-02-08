# Welcome to the TextEditorEngine wiki!
## Overview of project
The engine provides a Text Buffer data structure that can be used to store data for an application, such as a text editor
## Project structure
root/src: the modules pertaining to manipulating a Text Buffer
root/src/File: contains code to read a file and load its contents into a buffer, and code to write a buffer's contents to storage
root/src/TextBuffer: contains code to create and manipulate a Text Buffer
root/src/gapBuffer: contains code to create and manipulate a Gap Buffer, a data structure that allows for efficient in-place insertion and in an array. Our Text Buffer contains many Gap Buffers to represent individual lines

How to use a Text Buffer:
1. Instantiate a Text Buffer object -> TextBuffer obj;
Methods to manipulate the TextBuffer:

