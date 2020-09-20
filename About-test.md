I wrote some test cases to ensure the functions are works well. please check "test" package.

Apart from that ,I worte all the cases following the "Example" given, see below.

`
======Example1=======

input:5 2

stack:[5, 2]

======Example2=======

input:2 sqrt

stack:[1.4142135623730951454746218587388284504413604736328125]

======Example3=======

input:5 2 -

stack:[3]

input:3 -

stack:[0]

======Example4=======

input:5 4 3 2

stack:[5, 4, 3, 2]

input:undo undo *

stack:[20]

input:5 *

stack:[100]

input:undo

stack:[20, 5]

======Example5=======

input:7 12 2 /

stack:[7, 6]

input:*

stack:[42]

input:4 /

stack:[10.5]

======Example6=======

input:1 2 3 4 5

stack:[1, 2, 3, 4, 5]

input:*

stack:[1, 2, 3, 20]

input:clear 3 4 -

stack:[-1]

======Example7=======

input:1 2 3 4 5

stack:[1, 2, 3, 4, 5]

input:* * * *

stack:[120]

======Example8=======

input:1 2 3 * 5 + * * 6 5

ERROR_INSUFFICIENT_PARAM
`