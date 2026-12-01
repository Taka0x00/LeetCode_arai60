問題 : https://leetcode.com/problems/move-zeroes/description/


## 1st
人間的に解くなら、もう一つ同じ長さの配列を用意して、非零の要素だけ新しい配列に入れていき、余った部分に0を入れる。最初からすべての要素を0にすれば最後に配列の末尾に0を代入する必要がなくなる。
```cpp
class Solution {
 public:
    void moveZeroes(std::vector<int>& nums) {
        int array_length = static_cast<int>(nums.size());
        std::vector<int> new_nums(array_length, 0);
        int counter = 0;
        for (int index = 0; index <= array_length - 1; index++) {
            if (nums[index] != 0) {
                new_nums[counter] = nums[index];
                counter++;
           }
        }
        
        for (int index = 0; index <= array_length - 1; index++) {
            nums[index] = new_nums[index];
        }
    }   
};
```

## 2nd
配列を新しく作らずに解く方法の模索


配列の零である要素が見つかったら、その番号をメモする。その後に非零要素が見つかったら、その要素をメモされた番号のindexに代入して、メモされた番号をインクリメントする。(ゼロの要素が連続していたらインクリメントするのは問題ないし、非零の要素が来たら、今度はそこを書き換えてゼロにするため。)
```cpp
class Solution {
 public:
    void moveZeroes(vector<int>& nums) {
        int first_zero_index = -1;
        for (int index = 0; index < static_cast<int>(nums.size()); index++) {
            if (nums[index] != 0 && first_zero_index >= 0) {
                nums[first_zero_index] = nums[index];
                nums[index] = 0;
                first_zero_index++;
            }
            else if (nums[index] == 0 && first_zero_index < 0) {
                    first_zero_index = index;
            }
        }
    }   
};
```
first_zero_indexを初期値-1に設定して、これが0未満なら配列の零要素が見つかっていないことを表したが、関数で明示的に書いたほうがいいのだろうか。

## 3rd
first_zero_indexという変数は初めて見つけたときは「最初の零」を表す変数だが、そのあとは「上書きする位置」を表す変数であるから、write_indexの方が意味が明確になる。
```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int write_index = 0;
        int array_length = static_cast<int>(nums.size());
        for (int read_index = 0; read_index < array_length; read_index++) {
            if (nums[read_index] != 0) {
                nums[write_index] = nums[read_index];
                write_index++;
            }
        }

        for (int index = write_index; index < array_length; index++) {
            nums[index] = 0;
        }
    }
};
```
この書き方は非零の要素を詰める部分と0を詰める部分を分けており、コードとしてはいいかもしれないが、非直感的で納得感が少し薄い。2ポインタ法という解法らしく、多分慣れていないからそう感じるのかもしれない。説明されたら時間をかけてようやく正しく動くことが理解できる。