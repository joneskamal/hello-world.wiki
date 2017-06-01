how do we get to command mode: esc

once we're there

:wq to write and quit


paticular line number
:34

line: 
go to the end of line 5
go to the start of line 0
dd to delete a line

undo:u 

working on multiples files at home

:splitt -/.bashrc

ctrl w to move between files

: hide closes a file
  

writing and exiting
:wq! write and quit no matter what. ! forces the command
:w write the file without quitting
:wq write and quits but if there is an error it will stop
:q! quits without writing the file even if there is an error

seach and replace: the most obtuse of vim command

Example
:%s/1/one/g

:puts us into command mode
%s tells us to search and replace through the entire file
/1 is the thing we are searching for and replacing
/one is the thing we are replacing /1 with
/g means to it globally
*this command would turn 111 into oneoneone or 102 into one02

:set paste Allow you to paste and retain formating(and i for insert mode)Welcome to the hello-world wiki!
