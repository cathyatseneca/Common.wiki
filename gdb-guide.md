gdb is the command line debugger.  Knowing even a few commands with GDB will help you more easily debug your code.

### Compiling for using gdb:

if you want to use gdb, you must compile with the -g flag.  This means simply adding -g somewhere in your command line.  For example suppose that you would normally compile with:

```
g++ file.cpp -std=c++0x
```
you would need to use:

```
g++ file.cpp -std=c++0x -g 
```



### Starting the debugger:

Once you compile your program you have an executable.  you can then run the executable inside the gdb debugger.  To start the debugger, execute the following command (assuming your executable is named a.out)

```
gdb a.out
```
Once you do that, you will see the following:

```
GNU gdb (GDB) SUSE (7.3-41.1.2)
Copyright (C) 2011 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "i586-suse-linux".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /home/catherine.leung/dsa555/dsa555-w17/a.out...done.
(gdb)
```

In the above, the (gdb) is the gdb prompt.  gdb accepts various commands.  When you start the debugger the program is NOT running.  It is simply loaded into the debugger and ready to be looked at.

### How to set a break point:

When an executable is loaded into gdb, the "current file" (ie file referred to by any line number without providing a file name) is the file where the main() function is located.  Before you run your program, it is often useful to set a ***breakpoint***.  A breakpoint is the place where you wish to stop your program before the code is executed.  to set a breakpoint in gdb, use:

```
break <linenumber>
```

for example:
```
break 10
```
will mean that once we start the program, the program will run until line 10 in the file containing main().  It will execute every line of code up to and including line 9, but not line 10.  Once we start running the program, gdb will stop the first time the code in line 10 is encountered, the debugger will stop.

If you have multiple source files, and you want to set a breakpoint in a specific file you can use the command:
```
break <filename>:<line number>
```
For example:
```
break myfile.cpp:10
```
will stop the program at line 10 of myfile.cpp

### Running your program 

When gdb is started, the program is not running.  This will give you the opportunity to add breakpoints.  To run your program, simply type: 

```
run
```

if your program has command line arguments you can supply them after run.  For example suppose that your executable (a.out) normally runs as follows:

```
a.out 100 100
```

you can run it in gdb with the command:

```
run 100 100
```

Using the run command will start your program inside gdb.  It will stop when one of the following occurs:

* your program completes execution
* some sort of interactive input is required by your program
* your program crashes
* a breakpoint is reached

In the first case, there really isn't anything more to it... your program ran
In the second case, you can provide the appropriate input for your program and your program will continue execution
In the third and fourth case, you can use additional gdb commands to look at variables, expressions and call stack to try to figure out what is wrong

### Seeing your Variables

In gdb there are two commands that will show you the values of your variables and expressions:

```
print <expression>
```

and

```
display <expression>
```

The expression can be as simple as a variable name to something far more complex.

For example suppose you have the following variable:

```
int* ptr;
```

The following expressions can be used with different results:

```
ptr - displays the address stored within ptr
*ptr - displays the value stored where ptr is pointing
&ptr - stores the address of ptr itself
```

Expressions can be as complicated as you like.  gdb will evaluate the expression and show you the results.

The difference between display and print are as follows.  print will print the result of <expression> exactly one time.  If you execute another line of code using the step/continue command, you will not see the result of the expression again without another print command.

display will try to display the result of the <expression> each time your program stops.

### Step

If you wish to execute the next instruction, use step.  Please note that step isn't per line.  For example suppose you have the following:

```
bool functionA(){
...
}
void functionB(){
   if(functionA()){
      ...
   }
}
```
if you are stopped at the line: if(functionA()) and you use the step command, gdb will actually take you into functionA as that is where the next instruction is.

### continue

sometimes you want to execute multiple steps before looking at variables again.  you can do this by setting more than one breakpoint (or by allowing program to hit the same breakpoint over and over).  If you wish to continue the program execution to the next break point, use the command:
```
continue
```

### where, up and down

One of the really good features about gdb is that it can let you see the stack of your function calls.  To look at your call stack use:

```
where
```
the where command will show you where your program is stopped (function and line number) and also where the call from the function was made.  Where will show you the call stack.

If you wish to look at a variable further up the stack (towards main) use the command:

```
up
```
until you reach the level of the call stack you are interested in.  You can then use print/display to look at any variables on that level.

```
down
```
allows you to move down the call stack toward where the program is stopped.

### Find the line causing a Segmentation Fault


If your program is crashing(segmentation fault), gdb allows you to easily find out where. Compile your program as described, and start it running.  You don't even need to set up breakpoints for this.  When your program crashes, you can use the ***where*** command to see where it crashed, and look at the variables involved.  If your crash is in a library function, use the up command to move up the call stack to point of function call.


