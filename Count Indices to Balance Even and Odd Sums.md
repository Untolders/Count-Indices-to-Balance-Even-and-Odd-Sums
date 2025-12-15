Given an array arr[], count the number of indices such that deleting the element at that index and shifting all elements after it one position left results in an array where the sum of elements at even indices equals the sum at odd indices.

Examples:
```
Input: arr[] = [2, 1, 6, 4]
Output: 1
Explaination: After removing arr[1], the resulting array will be [2, 6, 4] the sums of elements at odd index is arr[1] = 6 and the sum of elements at even index is arr[0] + arr[2] = 6.
```
```
Input: arr[] = [1, 1, 1]
Output: 3
Explaination: Removing any element makes the sum of odd and even indexed elements equal.
```
Constraints:
1 ≤ arr.size() ≤ 105
0 ≤ arr[i] ≤ 104


```cpp
class Solution {
  public:
    int cntWays(vector<int>& arr) {
         int n = arr.size();
        int x = 0, y = 0;
        for (int i = 0; i < n; i++)
            if (i & 1)
                y += arr[i];
            else
                x += arr[i];
        int a = 0, b = 0, cnt = 0;
        for (int i = 0; i < n; i++)
        {
            if (i & 1)
            {
                y -= arr[i];
                cnt += (a + y == b + x);
                b += arr[i];
            }
            else
            {
                x -= arr[i];
                cnt += (a + y == b + x);
                a += arr[i];
            }
        }
        return cnt;
    }
};
```
