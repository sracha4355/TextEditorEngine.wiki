# Welcome to the TextEditorEngine wiki!
## Overview of project
The engine provides a Text Buffer data structure that can be used to store data for an application, such as a text editor
## Project structure
root/src: the modules pertaining to manipulating a Text Buffer

root/src/File: contains code to read a file and load its contents into a buffer, and code to write a buffer's contents to storage

root/src/TextBuffer: contains code to create and manipulate a Text Buffer

root/src/gapBuffer: contains code to create and manipulate a Gap Buffer, a data structure that allows for efficient in-place insertion and in an array. Our Text Buffer contains many Gap Buffers to represent individual lines

How to use a Text Buffer:
- The underlying structure is a red-black tree. Each node is represented by a key which is a integer, representing the line number, and the node will have a corresponding GapBuffer, the place where data will be store
1. Instantiate a Text Buffer object -> TextBuffer obj;
Methods to manipulate the TextBuffer:
*These methods belong to the TextBuffer class*
bool insert(char) : 
- method to insert a char into the buffer based on the current position in buffer
- position is determined based on the buffer's currentLine and the position of the gap in the GapBuffer's whose key matches the value of the current line
- example: if m_currentLine, a member variable of the TextBuffer class is set to 1, then using insert will insert a letter into the gap of the GapBuffer in the node with a key of 1. Remember, TextBuffer is red-black tree, a self-balancing binary search tree.

bool insert(string):
- does the same thing as bool insert(char) but a string is inserted into the gap of the GapBuffer we are on
		

void setCurrentLine(int): 
- sets m_currentLine, once we set this variable, our operating manipulate the GapBuffer pertaining to the value of m_currentLine
	
bool remove():
- based on the current location in the TextBuffer, remove can combine two lines into one or remove a character on the current line, the value of m_currentLine.
- if the beginning of the gap of our current GapBuffer is at the beginning of the then logically, the current line will be merged with the line above it when a remove operation occurs
	Ex:
	Hello world
	Hello next line
	- if the Gap Buffer's gap of line 2 is at the beginning, a 
	remove operation will result in 
	Hello worldHello 

			
		void createNewLine();
		
		/* shifts a portion of text onto a line under the currentLine, how much of the text depends
		on the position in buffer */
		void shiftLines(char nlEscSeq = '\n');
		
		/* Need to be implemented but it will be used to read and write the buffer to a file */
		void readInFile(string);
		void writeToFile(string);
	
		// empties content of line
		void clearLine(int);
		
		// move position in the buffer
		int moveRight();
		int moveLeft();
		int moveUp();
		int moveDown();
		
		//move to private later
		int getNumOfLines();
		int getCurrentLine();	
		void dump();		
		void getInfo();
		
		/* get the reference to the gapBuffer that represents a line in our TextBuffer */
		GapBuffer* getLine(int);
			
		// shifts all line up by 1 with respect to the current line
		void shiftLinesUp();
		// shifts all down up by 1 with respect to the current line
		void shiftLinesDown();
		
		// get the contents of a line in string format
		string getLineContents(int);
