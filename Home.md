This code calculate all the i-bit-different strings from original string with the range of i from 1 to a fixed number m.
First,it calculate all the strings which is 1 bit different from original string,and insert all these strings to a Queue.
Then,it dequeue the first string of the Queue,and change another bit whose order is bigger than the chosen string's changed bit.
Do it until the Queue is empty.

PS:when n and m is big,it will run out the memory.So I made a limitation to the length of Queue,and create a temp file to store the strings which can't inserted into Queue when Queue got full.

