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



notes: <br>
* to increment a pointer you can use ++ so for example: *string pointer = &example. ptr++ will increment the address using sizeof(string)? 
