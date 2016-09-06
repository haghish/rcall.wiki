### `echo` program
To demonstrate embedding R in Stata programs, I begin with a simple program that echoes the given string.

    program echo
	Rcall vanilla: cat(`0')
    end
	
    . echo "Hello World"
    Hello World
