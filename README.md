# aug14_2025
The problem that i solved today in leetcode

You are given a string num representing a large integer. An integer is good if it meets the following conditions:

It is a substring of num with length 3.
It consists of only one unique digit.
Return the maximum good integer as a string or an empty string "" if no such integer exists.

Note:

A substring is a contiguous sequence of characters within a string.
There may be leading zeroes in num or a good integer.

Code:
class Solution {
    public String largestGoodInteger(String num) {
        int n=num.length();
        int max=-1;
        String res="";
        for(int i=0;i<n-2;i++)
        {
            if(num.charAt(i)==num.charAt(i+1) && num.charAt(i+1)==num.charAt(i+2))
            {
                int val=Integer.valueOf(num.substring(i,i+3));
                if(val>max)
                {
                    max=Math.max(max,val);
                    res=num.substring(i,i+3);
                }
            }
        }
        return res;
    }
}
