Tokens : The smallest individual units of a C- program are called Tokens. Key words, Identifiers, Constants, Operators, Delimiters.
Key words : have a predefined meaning and these meanings cannot be changed. All keywords must be written in small letters (except additional c99 keywords).
Identifiers : names of variables, functions, structures, unions, macros, labels, arrays etc.,
        Rules for define identifiers :
           a) First character must be alphabetic character or under score
           b) Second character onwards alphabetic character of digit or under score.
           c) First 63 characters of an identifier are significant.
           d) Cannot duplicate a key word.
           e) May not have a space or any other special symbol except under score.
           f) C – language is Case-sensitive.
Constants : fixed values that do not change during execution of a program. 
       Boolean constants : 0 ( false) and 1 (true)
       Character constants :
           only one character enclosed between two single quotes
            ( except  escape  characters ). 
           wide character type - wchar_t - for Unicode characters.
       Integer constants : +123, -3454 , 0235 (octal value),
                                        0x43d98 ( hexa - decimal value) 
                                        54764U, 124356578L, 124567856UL
       Float constants : 0.2 , 876.345, .345623 , 23.4E+8, 47.45e+6
       String Constants : “Hello world” , “Have a nice day!”
       Complex Constants : real part + imaginary part * I  ex : 12.3 + 3.45 * I
Operators : a symbol, which indicates an operation to be performed. Operators are used to manipulate data in program.
Delimiters : Language Pattern of c-language uses special kind of symbols
: (colon, used for labels) ; (semicolon terminates statement ) ( ) parameter list     [ ] ( array declaration and subscript ),      { } ( block statement )
    # ( hash for preprocessor directive )      , (comma variable separator )
