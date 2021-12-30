#  Batch Input Mode

## Overview

Classic Nial has two basic modes of input, interactive terminal input and file input (using *loaddefs*).

In the interactive terminal mode Nial reads and evaluates one line at a time from the standard input. In this mode it is not possible to enter a multi-line statement at the terminal or to write a simple shell application in Nial using the *here doc* approach..

In the *loaddefs* mode Nial reads lines from a file and groups them into blocks terminated by lines of whitespace characters and evaluates the blocks one at time.

The batch input mode is a combination of these two approaches and is aimed at reading Nial from the standard input in a non-interactive mode.

The goals are 

1. Easily supporting the integration of Nial with Editors and IDEs. 
2. Allowing for simple executable Nial programs that reside in one file.

Batch input mode is started by using the command line option *-b* instead of *-i*. All other options behave as normal.

## Examples

### Simple Nial Script

The following shows a simple (but corny :-)) UNIX style multi-line Nial script in one file.

    #!/bin/sh
    nial -b -- $* <<EOF

    # This is a simple Nial script. It can be extended with loaddefs or 
    # library statements and use all of Nial's primitives, operators etc.
    
    write 'Merry Christmas';
    i := 0;
    while i < 3 do
      write 'Ho';
      i := i + 1;
    end
    EOF

The script can be saved in a file, e.g. *hohoho*, made executable using *chmod +x hohoho* and run as a standalone program.

### Emacs Integration

The Emacs mode developed and contributed by *tangentstorm* has been modified to use the batch mode flag. 

With this it is possible to develop Nial code in a more flexible manner. You can edit your code in emacs with syntax highliting and experiment by sending portions of the code to a Nial interpreter as you develop.



    