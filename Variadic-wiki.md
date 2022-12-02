Welcome to the great world of variadic,
it's not that hard that u imagined . the magic of variadic functions lies on making the program more flexible because it can takes one fixed argument and variable number of arguments , How cool is that ? So cool .
To make a proper variadic functions you will need only four (4) main things = (va_list - va_strat - va_arg - va_end)

1 - va_list(name of the group) : it comes in the beginning of your program and u create a list of argument giving in the parameter

2 - va_start(name of the group , the last argument) : it comes after , and you assign with it when the arguments will start coming (you give it the last fixed arg)

3- va_arg(the name of the group , type of param) : it looks like read() , it gives a parameter and every-time u call it , it gives u the next argument automatically 

4- va_end(name of the group) : finally this is only end the va_arg and it comes at the end of your program and u can't call va_arg after it 