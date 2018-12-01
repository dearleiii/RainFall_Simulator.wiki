GCC supports different dialects of C++, corresponding to the multiple published ISO standards. Which standard it implements can be selected using the -std= command-line option.

Compile C++11: 
`$ g++ -std=c++11 your_file.cpp -o your_program`
or: 
`$ g++ -std=c++0x your_file.cpp -o your_program`

`g++ -std=c++11 -Wall -Wextra -Werror main.cpp -o main`

-Wall — enables all major warnings.
-Wextra — enables other important warnings.
-Werror — make all warnings into errors, causing compilations to fail if any warnings are reported.

