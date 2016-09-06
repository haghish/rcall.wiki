### `echo` program
To demonstrate embedding R in Stata programs, I begin with a simple program that echoes the given string.

    program echo
        Rcall vanilla: cat(`0')
    end

Now we can use th program to echo a string or a scalar (using `st.scalar`) in Stata	

    . echo "Hello World"
    Hello World
