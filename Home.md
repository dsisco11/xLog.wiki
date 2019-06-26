xLog is a versatile multithreaded logging/console manager.
Since programs are becoming increasingly multithreaded and asynchronous managing logs has become more complex.
You can get race conditions where two lines of text from seperate threads overlap eachother among other issues.
xLog solves this problem!

xLog implements an simple VTS /xTerm code interpreter which means it will automatically ensure log lines are correctly colored in a windows console if they contain linux terminal color codes.

In addition if you are developing for a **Linux server** environment you will be working with the Console a LOT.
It can take time and effort to make things look nice.
xLog makes this with the introduction of ConsoleWidgets, which allow for a wide range of console text manipulation.
A console widget can be anything from an updating countdown or progress bar to prompting for type specific user input, like an enum value name or one from a set of a few options specified, rejecting any invalid input and automatically prompting the user again.