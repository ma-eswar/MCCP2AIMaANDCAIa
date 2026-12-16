## 3. Longest Substring Without Repeating Characters
- **Link:** [LeetCode](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
- **Pattern:** Sliding Window, HashSet
- **Complexity:** Time $O(n)$ | Space $O(\min(n, m))$
- **Note:** Shrink window from `l` while `H.contains(s.charAt(r))`.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int l = 0;
        int wincount = 0;
        int maxWin = 0;
        HashSet<Character> H = new HashSet<>();
        
        for (int r = 0; r < s.length(); r++) {
            while (H.contains(s.charAt(r))) {
                H.remove(s.charAt(l));
                l++;
            }
            
            H.add(s.charAt(r));
            wincount = r - l + 1;
            maxWin = Math.max(maxWin, wincount);
        }
        
        return maxWin;
    }
}
```
