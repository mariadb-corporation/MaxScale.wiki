The purpose of a coding style and accompanying guidelines is to make the reading and comprehension of the code easier. Reading prose would also be much harder, should the punctuation rules differ from chapter and paragraph to the next.

**NOTE** As long as this line is here, this is still under work.

## Coding Style

In general, these *must* be followed.

### General

* Only spaces, no tabs.
* Indentation depth 4 spaces.
* No trailing white space.
* Maximum line length 110 characters.

### Indentation Style

* [Allman](https://en.wikipedia.org/wiki/Indent_style#Allman_style)

    The brace associated with a control statement is placed on the next line, indented to the same level as the control statement. Statements within the braces are indented to the next level.

        if (something)
        {
           do_this();
        }
        else
        {
            do_that();
        } 

### Punctuation

* Keywords are following by a space.
        if (something)
           ...;

        while (something)
           ...;

        

## Guidelines

In general, these *should* be followed.