xLog is a versatile multi-threaded logging/console manager.   
Some of xLogs features include:   
* Multithreaded logging
* Colored logs via xTerm/VTS color code emulation
* Automatic logfile rollover upon date changes
* Easy type-restricted console input

## Multi-threaded   
Programs are becoming increasingly multi-threaded and managing logs has become more complex due to race conditions, two lines of text from separate threads can print at the same time and overlap each other.
xLog solves this problem!   

## VTS/xTerm Support   
xLog implements a simple VTS/xTerm code interpreter which means it will automatically ensure log lines are correctly colored in a windows console if they contain Linux terminal color codes.   

## Console Widgets
If you are developing for a **Linux server** environment you will be working with the Console a LOT.   
It can take time and effort to make things look nice, xLog makes this easy with the introduction of ConsoleWidgets.   
ConsoleWidgets allow for a wide range of console text manipulation.   
A console widget can be anything from an updating countdown or progress bar to prompting for type specific user input, like an enum value name or one from a set of a few options specified, rejecting any invalid input and automatically prompting the user again.

