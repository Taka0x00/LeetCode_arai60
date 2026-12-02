## 1st
二つの文字列それぞれにポインタを走らせて、文字が一致するかを確かめて、最後まで走り切ることが出来るかどうかを確かめる。
```cpp
class Solution {
 public:
    bool isSubsequence(string s, string t) {
        int first_pointer = 0;
        int second_pointer = 0;
        for (second_pointer = 0; second_pointer < static_cast<int>(t.size()); second_pointer++) {
            if (s[first_pointer] == t[second_pointer]) {
                first_pointer++;
            }
        }
        if (first_pointer == static_cast<int>(s.size())) {
            return true;
        }
        else {
            return false;
        }
    }
};
```
変数等の細かい修正後
```cpp
class Solution {
 public:
    bool isSubsequence(string s, string t) {
        int s_index = 0;
        
        for (int t_index = 0; t_index < static_cast<int>(t.size()); t_index++) {
            if (s[s_index] == t[t_index]) {
                s_index++;
            }
        }
        return s_index == static_cast<int>(s.size());
    }
};
```