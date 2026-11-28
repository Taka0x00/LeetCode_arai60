# step1 
手作業でどのようにするかを考えたとき、前から0でない要素を探して前に詰めていく。
```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int zero_count = 0;
        int array_length = static_cast<int>(nums.size());
        int counter = 0;
        while (counter < array_length - zero_count) {
            while (nums[counter] == 0) {
                zero_count++;
                nums[counter] = nums[array_length - zero_count];
                nums[array_length - zero_count] = 0;
            }
            counter++;
        }

        for (int i = 0; i < array_length - zero_count; i++) {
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