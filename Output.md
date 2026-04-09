# Binary Search AI Generated Content
## Concept Explanation:-

Real-Life Analogy: Finding a Name in a Dictionary

Imagine you want to find the word “Mango” in a dictionary.

How would you do it?
You don’t start from page 1, right?
You open the dictionary somewhere in the middle.
Now check:
If the page shows words starting with “H”, your word (“Mango”) must be after this page.
So you ignore the first half and go to the middle of the remaining pages.
Repeat this process until you find the word.

👉 Each time, you eliminate half of the remaining pages.

💡 That’s exactly how Binary Search works!
Steps:
Start with the middle element of the sorted array.
Compare it with your target:
If equal → ✅ Found!
If target is smaller → search left half
If target is larger → search right half
Repeat until found or no elements left.
🔢 Example

Array: [2, 5, 8, 12, 16, 23, 38]
Target: 16

Middle = 12
→ 16 > 12 → go right
New middle = 23
→ 16 < 23 → go left
New middle = 16
→ ✅ Found!
⚡ Why is it powerful?
Normal search (linear) → checks one by one
Binary search → cuts half every time

👉 Much faster for large data!

⚠️ Important Condition

✔ The list must be sorted
Otherwise, Binary Search won’t work.

Simple code -

    int binarySearch(int arr[], int n, int target) {
    int left = 0, right = n - 1;
    while (left <= right) {
        int mid = (left + right) / 2;

        if (arr[mid] == target)
            return mid;
        else if (arr[mid] < target)
            left = mid + 1;
        else
            right = mid - 1;
    }

    return -1; // not found
    }
One-line Summary

👉 Binary Search = “Check middle → eliminate half → repeat”    

**Note:** The response included code even though it was not explicitly asked. This shows that basic prompts may generate unstructured or extra information.

## Detailed Explanation:-
Binary Search (Structured Explanation)
1️⃣ Step-by-Step Algorithm

👉 Pre-condition: Array must be sorted

Algorithm:
Initialize:
left = 0
right = n - 1
Repeat while left <= right:

Find middle index:

mid = (left + right) / 2
Compare:
If arr[mid] == target → ✅ return index
If arr[mid] < target → search right half
→ left = mid + 1
If arr[mid] > target → search left half
→ right = mid - 1
If loop ends → ❌ element not found → return -1
2️⃣ Dry Run Example
Input:

Array: [2, 5, 8, 12, 16, 23, 38]
Target: 16

Step 1:
left = 0, right = 6
mid = 3 → value = 12

👉 16 > 12 → move right
→ left = 4

Step 2:
left = 4, right = 6
mid = 5 → value = 23

👉 16 < 23 → move left
→ right = 4

Step 3:
left = 4, right = 4
mid = 4 → value = 16

👉 ✅ Found at index 4

3️⃣ Time and Space Complexity
⏱ Time Complexity:
Best Case: O(1) (element found at middle)
Worst Case: O(log n)
Average Case: O(log n)

👉 Because search space is halved every step:

n → n/2 → n/4 → n/8 → ...
💾 Space Complexity:
Iterative version: O(1) (no extra space)
Recursive version: O(log n) (call stack)
4️⃣ Edge Cases (Very Important 🚨)
⚠️ 1. Empty Array
if (n == 0) → return -1
⚠️ 2. Single Element
[5], target = 5 → found
[5], target = 3 → not found
⚠️ 3. Element Not Present
Loop ends when left > right
⚠️ 4. Duplicate Elements
Binary search may return any one occurrence, not necessarily first/last
👉 Use modified binary search for:
First occurrence
Last occurrence
⚠️ 5. Integer Overflow (Important in interviews ⚡)

Instead of:

mid = (left + right) / 2

Use:

mid = left + (right - left) / 2
⚠️ 6. Unsorted Array

❌ Binary Search will fail
👉 Always ensure sorting first

🎯 Final Summary
Works only on sorted data
Repeatedly divides search space into half
Extremely efficient → O(log n)
Watch out for edge cases & overflow

## Code:-C++ Code:
Binary Search (Iterative)

     #include <iostream>
     using namespace std;
    int binarySearch(int arr[], int n, int target) {
    int left = 0;          // starting index
    int right = n - 1;     // ending index
    while (left <= right) {
        // Find middle index (safe way to avoid overflow)
        int mid = left + (right - left) / 2;

        // Case 1: Element found
        if (arr[mid] == target) {
            return mid;
        }
        // Case 2: Target is greater → search right half
        else if (arr[mid] < target) {
            left = mid + 1;
        }
        // Case 3: Target is smaller → search left half
        else {
            right = mid - 1;
        }
    }

    // Element not found
    return -1;
    }

    int main() {
    int arr[] = {2, 5, 8, 12, 16, 23, 38};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 16;

    int result = binarySearch(arr, n, target);

    if (result != -1)
        cout << "Element found at index: " << result;
    else
        cout << "Element not found";

    return 0;
    }

Explanation (Line by Line)

🔹 1. Initialization
int left = 0;
int right = n - 1;
We start searching from the entire array
🔹 2. Loop Condition
while (left <= right)
Continue searching until the range is valid
🔹 3. Find Middle Element
int mid = left + (right - left) / 2;
Prevents overflow (important in interviews ⚡)
🔹 4. Comparison
✅ If element matches:
if (arr[mid] == target)

→ Return index

➡️ If target is larger:
else if (arr[mid] < target)
    left = mid + 1;

→ Ignore left half

⬅️ If target is smaller:
else
    right = mid - 1;

→ Ignore right half

🔹 5. Not Found Case
return -1;
If loop ends → element doesn’t exist
⚡ Key Points to Remember
✔ Array must be sorted
✔ Time Complexity: O(log n)
✔ Space Complexity: O(1)
✔ Use safe mid formula to avoid overflow
🔁 Bonus: Recursive Version

    int binarySearchRecursive(int arr[], int left, int right, int target) {
    if (left > right)
        return -1;

    int mid = left + (right - left) / 2;

    if (arr[mid] == target)
        return mid;
    else if (arr[mid] < target)
        return binarySearchRecursive(arr, mid + 1, right, target);
    else
        return binarySearchRecursive(arr, left, mid - 1, target);
        }
🎯 Final One-Line Understanding

👉 Binary Search = “Check middle → decide direction → repeat”

## Practice Questions:-

Here are 5 well-structured Binary Search coding questions (Easy → Medium) 👇

🧩 Binary Search Practice Questions
1️⃣ Basic Binary Search (Easy)

Problem:
Given a sorted array arr[] of size n and a target value x, return the index of x. If not found, return -1.

Example:

Input: arr = [1, 3, 5, 7, 9], x = 5  
Output: 2

👉 Goal: Test basic understanding of binary search

2️⃣ First Occurrence of Element (Easy-Medium)

Problem:
Given a sorted array with duplicate elements, find the first occurrence of a target element.

Example:

Input: arr = [1, 2, 2, 2, 3, 4], x = 2  
Output: 1

👉 Hint: Move left even after finding target

3️⃣ Last Occurrence of Element (Easy-Medium)

Problem:
Given a sorted array with duplicates, find the last occurrence of a target element.

Example:

Input: arr = [1, 2, 2, 2, 3, 4], x = 2  
Output: 3

👉 Hint: Move right after finding target

4️⃣ Count Occurrences of Element (Medium)

Problem:
Count how many times a target element appears in a sorted array.

Example:

Input: arr = [1, 2, 2, 2, 3, 4], x = 2  
Output: 3

👉 Hint:
Count = (last occurrence − first occurrence + 1)

5️⃣ Find Square Root (Binary Search on Answer) (Medium)

Problem:
Given a non-negative integer x, find the integer square root (floor value).

Example:

Input: x = 10  
Output: 3

👉 Hint:
Search in range [0, x] using binary search

🎯 Bonus Tip (Very Important 🚀)

👉 Binary Search is not just for arrays. It is also used in:

Search space problems (like square root)
Optimization problems (minimum/maximum value)

## Improved Output:-
Here’s a complete, beginner-friendly guide to Binary Search in a clean structure 👇

🔍 Binary Search
🧠 1. Simple Explanation

Binary Search is a fast way to find an element in a sorted array
Instead of checking one by one, it:
👉 checks the middle element
👉 then removes half of the data

📌 Rule: Array must be sorted

📖 2. Real-Life Analogy

Imagine finding a word in a dictionary:

You open the book in the middle
If your word comes after, go to the right half
If it comes before, go to the left half
Repeat until you find it

👉 Each time you cut the search area in half

⚙️ 3. Step-by-Step Algorithm
Set:
left = 0
right = n - 1
While left <= right:

Find middle:

mid = left + (right - left) / 2
Compare:
If arr[mid] == target → ✅ return index
If arr[mid] < target → move right
→ left = mid + 1
If arr[mid] > target → move left
→ right = mid - 1
If not found → return -1
🔄 4. Dry Run Example

Array: [2, 5, 8, 12, 16, 23, 38]
Target: 16

Step 1:
left = 0, right = 6
mid = 3 → value = 12
👉 16 > 12 → go right → left = 4
Step 2:
left = 4, right = 6
mid = 5 → value = 23
👉 16 < 23 → go left → right = 4
Step 3:
left = 4, right = 4
mid = 4 → value = 16
👉 ✅ Found!

5. C++ Code

       #include <iostream>
       using namespace std;

       int binarySearch(int arr[], int n, int target) {
       int left = 0;
       int right = n - 1;

       while (left <= right) {
        // Safe middle calculation
        int mid = left + (right - left) / 2;

        if (arr[mid] == target)
            return mid;

        else if (arr[mid] < target)
            left = mid + 1;

        else
            right = mid - 1;
       }

       return -1; // not found
       }

       int main() {
       int arr[] = {2, 5, 8, 12, 16, 23, 38};
       int n = sizeof(arr) / sizeof(arr[0]);
       int target = 16;

       int result = binarySearch(arr, n, target);

       if (result != -1)
        cout << "Found at index: " << result;
       else
        cout << "Not found";
       }
 6. Practice Questions

1. Basic Search
Find target in sorted array
Return index or -1
2. First Occurrence
Find first position of element in duplicates
3. Last Occurrence
Find last position of element
4. Count Occurrences
Count how many times element appears
5. Square Root (Binary Search on Answer)
Find integer square root of a number
🎯 7. Summary
✔ Works only on sorted arrays
✔ Divide search space into half each time
✔ Time Complexity: O(log n)
✔ Very important for coding interviews
🚀 One-Line Idea

👉 “Check middle → decide direction → repeat”

## Observations

- Basic prompts give generic output
- Structured prompts give better clarity
- Adding constraints improves usefulness
- Iterative prompting improves quality significantly
