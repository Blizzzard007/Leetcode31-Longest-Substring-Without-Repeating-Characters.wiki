Welcome to the Leetcode31-Longest-Substring-Without-Repeating-Characters wiki!


public int lengthOfLongestSubstring(String s) {
        if(s==null||s.length()==0) return 0;
        int len = Integer.MIN_VALUE;

        for(int i=0;i<s.length();i++){
            HashSet<Character> set = new HashSet<Character>();
            for(int j=i;j<s.length();j++){
                
                char c = s.charAt(j);
                if(!set.contains(c)){
                    set.add(c);
                    len = Math.max(len, s.substring(i, j).length()+1);
                }
                else{
                    break;
                }

            }
        }
        return len;
    }  
这是brute force做法 在leetcode里面测试会超时，但是是正确的，主要的思想就是 在大循环里面创建一个HashSet,在小循环里面判断字符是不是在里面，如果在里面的话，就break,大循环的i+1，继续往下走.