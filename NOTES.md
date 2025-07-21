These are notes on my solutions to the programming problems and exercises in the Algorithms, Data Structures and Programming Challenges repository.  

### Binary-Hex-Decimal

### Binary-Search

### Bit-Manipulation  

### Grids and Histograms

### Linked List Arithmetic
This is a self-assigned project, inspired by the linked list chapter in _**Think Like a Programmer**_.  

![Think Like A Programmer][tlap]

It occurred to me that you could use linked lists in **C++** to represent integers; each list node stores a single decimal digit of a full decimal integer.  
This way arbitrarily large integers can be represented, limited essentially by RAM storage, not by processor word size.  
I started by simply representing a decimal number in a linked list. The [initial code](https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/refs/heads/main/Linked-List-Arithmetic/Double-Linked-List-Numbers/TLAP_double_linked_list_numbers.cpp) simply iterates through a list and displays the resulting integer.  
```cpp
void printNumber(listNumber n)
{
	listNode* p_node = n;
	while (p_node != NULL) {
		cout << p_node->digit;
		p_node = p_node->next_node;
	}
}
```
The next step was implementing basic arithmetic operations.  I realised I only needed to traverse the list in one direction for each arithmetic operation, so I changed the list node definition to be singly linked from this point.  
```cpp
struct listNode {
    int digit;
    listNode* next;
};
typedef listNode* listNumber;
```
  * This basic solution merely represents the numbers with no useful operations other than printing them to the screen
    * [linked list integers v1](https://github.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/blob/main/Linked-List-Arithmetic/Double-Linked-List-Numbers/TLAP_double_linked_list_numbers.cpp) (doubly linked list solution) -- **C++**
  * Once I decided to implement addition and subtraction I realised I only needed to 
    * [linked list integers v2 (with arithmetic operations)](Linked-List-Arithmetic/Linked-List-Numbers/TLAP_linked_list_numbers.cpp) -- **C++**
    * [linked list signed integers (with arithmetic operations)](Linked-List-Arithmetic/Linked-List-Numbers-Signed) -- **C++**


### Puzzles





<!-- link shortcuts -->

[leetcode]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/leetcode_alpha.png
[k&r]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/K&R_cover_small.png
[ejs]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/EloquentJavaScript_cover_small.jpg
[tlap]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/think-like-a-programmer_cover_small.png
[2dgpg]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/2d-graphics-programming.jpg
[pctm]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/programming-challenges-training-manual.jpg
[lcpg]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/learning-csharp-programming-games.jpg
[cppy]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/computation-and-programming-python.jpg