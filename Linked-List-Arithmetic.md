This is a self-assigned project, inspired by chapter 4 of  _**Think Like a Programmer**_, which deals with pointers and dynamic memory.  

![Think Like A Programmer][tlap]

>A good problem solver could have developed any of the previous solutions given enough time 
and careful thought.  
>Most programmers, however, wouldn’t come up with 
the linked list concept without help.

_**Think Like A Programmer**_ teaches **C++** -- or rather, it teaches programming *using* **C++**, but the concepts can be applied to almost any other language.  The author stresses that, even if you go on to work in a managed language like **Java**, learning how to use pointers in **C/C++** will teach you a lot about memory allocation and stack vs heap memory, which are invaluable in any programming context.


Once I worked through the chapter and grasped the basics it occurred to me that you could use linked lists in **C++** to represent integers.  
In such a data structure each list node stores a single decimal digit of a full decimal integer. So the integer '1' would be a linked list with one single node. '256' would be a linked list with three nodes, etc.  

Using a list in this way means arbitrarily large integers can be represented, limited essentially by RAM storage, not by processor word size.  
Of course it's not very fast or memory efficient to store integers in this way, but I thought it was interesting as a programming exercise and a good way to consolidate what I'd learned.  

I started by simply representing a decimal number in a linked list:  
```cpp
struct listNode {
    int digit;
    listNode* next_node;
    listNode* previous_node;
};
```
Creating a list is fairly straightforward; I pass a char array of characters representing a number, such as `char number[] = "12345"` to the `createNumber` function, which iterates through the array, setting the value of the digit member int to the current array character.
```cpp
int ASCII_OFFSET = 48; /* we'll use this to get the integer value of a numerical character, e.g.
the character 7 is stored as the character code value 55, so when we treat the value as an integer,
55 is what we get. To get 7 we subtract 48.
 */
listNode* p_num = new listNode;
listNode* p_prev = new listNode;
listNode* p_next = new listNode;
listNumber newNumber;

int i = 0;
int listStart = i;
while (array[i] != '\0') {
		p_num = new listNode; // create a new node for each digit in the char array
		p_num->digit = array[i] - ASCII_OFFSET; // subtract 48 to get the integer value of the character
		if (i == listStart) {
			p_num->previous_node = NULL;
		}
		else {
			p_num->previous_node = p_prev;
		}
		p_prev = p_num;
		i++;
	}
```
My [initial implementation](https://github.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/blob/main/Linked-List-Arithmetic/Double-Linked-List-Numbers/TLAP_double_linked_list_numbers.cpp) simply iterates through a list and displays the resulting integer.  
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
The next step was implementing basic arithmetic operations.  
I realised I only needed to traverse the list in one direction for each arithmetic operation, so I changed the list node definition to be singly linked from this point.  
```cpp
struct listNode {
    int digit;
    listNode* next;
};
typedef listNode* listNumber;
```
In the code I've named the pointer to the next node `next` but it could equally be called `previous` (or anything at all as long as you use it consistently). The pointer doesn't *inherently* point to the next node, and the same pointer could be used to iterate through the list in either direction.  
In retrospect this is possibly not the wisest name, although it seems sensible to suggest *some* kind of direction of travel, and something like `prev_or_next` would be cumbersome and confusing.  





<!-- External links -->
[notes]: Notes.md
[tlap]: https://raw.githubusercontent.com/cruelandunusual/Algorithms-Data-Structures-and-Programming-Challenges/main/.assets/think-like-a-programmer_cover_small.png
