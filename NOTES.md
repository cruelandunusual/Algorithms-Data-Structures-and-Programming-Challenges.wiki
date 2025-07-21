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
I started by simply representing a decimal number in a linked list:  
```cpp
struct listNode {
	int digit;
	listNode* next_node;
	listNode* previous_node;
};
```
The [initial code](https://github.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/blob/main/Linked-List-Arithmetic/Double-Linked-List-Numbers/TLAP_double_linked_list_numbers.cpp) simply iterates through a list and displays the resulting integer.  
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
In the code I've named the pointer to the next node `next` but it could equally be called `previous` (or anything at all as long as you use it consistently). The pointer doesn't *inherently* point to the next node, and the same pointer could be used to iterate through the list in either direction.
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