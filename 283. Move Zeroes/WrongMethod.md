問題 : https://leetcode.com/problems/move-zeroes/description/


以下は問題設定を勘違いして解いたものになります


勘違いした設定 : 0の要素を末尾に持っていき、非ゼロの要素をソートせよ


手作業でどのようにするかを考えたとき、前から0でない要素を探して後ろの要素と交換していき、最終的に末尾が0の列になるようにする。
```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int array_size = static_cast<int>(nums.size());
        int nonzero_end = array_size - 1;
        int scan_index = 0;
        while (scan_index <= nonzero_end) {
            if (nums[scan_index] == 0) {
                nums[scan_index] = nums[nonzero_end];
                nums[nonzero_end] = 0;
                nonzero_end--;
            }
            else {
                scan_index++;
            }
        }

        for (int i = 0; i <= nonzero_end; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i - j - 1] > nums[i - j]) {
                    int mem = nums[i - j - 1];
                    nums[i - j - 1] = nums[i - j];
                    nums[i - j] = mem;
                }
            }
        }
    }
};
```