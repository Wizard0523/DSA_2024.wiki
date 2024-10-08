Problem 2

The challenge is to find the longest sub string without duplicate characters. At first I wanted to brute force it with loops, but it quickly became complicated, and computationally expensive. 

Here is the pseudo code I started to write for that approach:

string substring = "" <br>
int maxLength = 0

loop through string s <br>
for each char in string s <br>
loop through substring <br>
if s[i] == substring[j] { <br>
substring = ""; <br>
break; <br>
} else { <br>
maxLength += 1; <br>
} <br>
return maxLength <br>

I looked at a solution, and they suggest a sliding window approach, where I create the subsets using a sliding window, then I can loop through the subsets to see which has the biggest length.

I'm going to use a vector to store my subsets because vectors are dynamically sized.

challenge: <br>
I need to keep track of the current sub string, within the pointer window. <br>
Are strings in c++ mutable? Yes. <br>
How does c++ allocate memory contiguously if strings are dynamic? <br>
https://www.geeksforgeeks.org/array-of-pointers-to-strings-in-cpp/ <br>
So what I know is that strings are char arrays terminated by a null char. <br>
when new chars are appended to a string how does it add it to the string? <br>

https://www.geeksforgeeks.org/stdstringappend-in-c/ <br>
this doesn't answer my question but it provides a method to append to a string to a string. I'm not sure how efficient this is for individual chars because I believe I'd have to cast them as a string which I'm assuming copies the value from the char to a char array (string), adding a null char to the end. 

In this picture they create an array that holds pointers to strings. This way pointers are stored in contiguous memory, and memory isn't wasted when strings are smaller than the allocated space. <br>
![image](https://github.com/user-attachments/assets/a8321c4b-b653-4870-bca6-3598aa18c0f4) <br>
This doesn't answer the question above, about appending to a string, but it is interesting to know. <br>

How do I avoid both of the pointers pointing to the same element? Comparing the de referenced values won't help because they might have different addresses but the same value, so I think I need to compare the addresses. 

notes: <br>
* to increment a pointer you can use ++ so for example: *string pointer = &example. ptr++ will increment the address using sizeof(string)? 





