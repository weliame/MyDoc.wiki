## Cursor

* j [or down-arrow]	move cursor down one line  
  k [or up-arrow]	move cursor up one line  
  h or <Backspace> [or left-arrow] move cursor left one character  
  l or <Space> [or right-arrow]	move cursor right one character  
* 0 (zero) move cursor to start of current line  
  $	move cursor to end of current line  
* w	move cursor to beginning of next word  
  b	move cursor back to beginning of preceding word  
* :0<Return> or 1G	move cursor to first line in file  
  :n<Return> or nG	move cursor to line n  
  :$<Return> or G	move cursor to last line in file  
* u     undo

## Copy and Paste

yy	copy (yank, cut) the current line into the buffer
Nyy or yNy	copy (yank, cut) the next N lines, including the current line, into the buffer
p	put (paste) the line(s) in the buffer into the text after the current line