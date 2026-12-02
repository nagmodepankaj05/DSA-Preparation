## Unit 2: Linked Lists in Data Structures and Algorithms (DSA)

2.1 Introduction to Linked List

A Linked List is a linear data structure used to store and manage a collection of data elements.
Unlike arrays, linked lists do not store elements in continuous memory locations. Each element is stored in a separate memory location and connected using pointers (references).

Example:
Suppose we want to store five numbers:
10, 20, 30, 40, 50
In an array, elements are stored continuously.

In a linked list, each element is connected to the next element.

Linked List Diagram:

+------+------+
|  10  | Next |---->
+------+------+
                  +------+------+
                  |  20  | Next |---->
                  +------+------+
                                     +------+------+
                                     |  30  | Next |---->
                                     +------+------+
                                                        +------+------+
                                                        |  40  | Next |---->
                                                        +------+------+
                                                                           +------+------+
                                                                           |  50  | NULL |
                                                                           +------+------+

Here:

10, 20, 30, 40, 50 are data elements.

Next stores the address/reference of the next node.

NULL indicates that there is no next node.


Advantages of Linked List

1. Dynamic memory allocation.


2. Easy insertion and deletion of elements.


3. Memory is allocated whenever required.


4. No need for continuous memory locations.


5. Useful for implementing stacks and queues.



Disadvantages of Linked List

1. Extra memory is required to store pointers.


2. Direct access to elements is not possible.


3. Searching takes more time compared to arrays.


4. Implementation is more complex than arrays.



Applications of Linked List

Music playlists.

Browser forward and backward navigation.

Undo and redo operations.

Stack and queue implementation.

Memory management.

Graph representation.



---

2.2 Definition of a Linked List

Definition:

A Linked List is a linear data structure in which elements are stored in separate memory locations called nodes, and each node contains data and a pointer (reference) to the next node.

A linked list mainly consists of two parts:

1. Data: Stores the actual value.


2. Pointer/Next: Stores the reference to the next node.



Structure of a Node:

+-------------+-------------+
|    DATA     |     NEXT    |
+-------------+-------------+

Example:

HEAD
 |
 v
+------+------+
|  10  |  *---|---->
+------+------+
                  +------+------+
                  |  20  |  *---|---->
                  +------+------+
                                     +------+------+
                                     |  30  | NULL |
                                     +------+------+

Important Terms:

Term	Meaning

Node	Individual element of a linked list
Data	Value stored inside a node
Pointer	Stores the reference of another node
Head	Points to the first node
Tail	Last node of the linked list
NULL	Indicates the end of the list


Remember: The Head pointer always points to the first node of a linked list.


---

2.3 Memory Allocation in a Linked List

Memory allocation means reserving memory space to store data.

In an array, memory is allocated in continuous locations.

But in a linked list, memory is allocated dynamically. Each node can be stored at a different memory location.

Example of Memory Allocation

Suppose we have three nodes:

HEAD
 |
 v
+------+------+
|  10  | 2000 |
+------+------+
           |
           v
       +------+------+
       |  20  | 5000 |
       +------+------+
                  |
                  v
              +------+------+
              |  30  | NULL |
              +------+------+

Suppose the memory addresses are:

Node	Memory Address	Data	Next Address

Node 1	1000	10	2000
Node 2	2000	20	5000
Node 3	5000	30	NULL


Here:

Node 1 is stored at address 1000.

Node 2 is stored at address 2000.

Node 3 is stored at address 5000.


Notice that the nodes are not stored in continuous memory locations.

The Next field connects these nodes.

Types of Memory Allocation

1. Static Memory Allocation

Memory is allocated before program execution.

Memory size is generally fixed.

Example: Arrays.


2. Dynamic Memory Allocation

Memory is allocated during program execution.

Memory can be allocated whenever required.

Example: Linked Lists.


Difference Between Array and Linked List

Array	Linked List

Continuous memory allocation	Non-contiguous memory allocation
Fixed size (in basic arrays)	Dynamic size
Direct access is possible	Sequential access is required
Insertion and deletion can be costly	Insertion and deletion can be easier
Less memory overhead	Extra memory required for pointers



---

2.4 Types of Linked Lists

There are mainly three types of linked lists:

1. Singly Linked List


2. Circular Linked List


3. Doubly Linked List



Let's understand each type.

2.4.1 Singly Linked List

Definition:

A Singly Linked List is a type of linked list in which each node contains two parts: data and a pointer to the next node.

Each node points to the next node, and the last node points to NULL.

Diagram

HEAD
 |
 v
+------+------+
|  10  | Next |---->
+------+------+
                  +------+------+
                  |  20  | Next |---->
                  +------+------+
                                     +------+------+
                                     |  30  | Next |---->
                                     +------+------+
                                                        +------+------+
                                                        |  40  | NULL |
                                                        +------+------+

Characteristics

1. Each node contains data and one pointer.


2. Traversal is possible only in the forward direction.


3. The last node points to NULL.


4. It requires less memory than a doubly linked list.


5. Insertion and deletion are possible.



Advantages

Simple to implement.

Requires less memory.

Dynamic memory allocation.

Easy insertion and deletion at the beginning.


Disadvantages

Cannot move backward.

Searching requires sequential traversal.

Accessing a particular position takes time.



---

2.4.2 Operations on a Singly Linked List

There are several operations performed on a singly linked list.

1. Insertion


2. Deletion


3. Traversal


4. Searching


5. Updating



Let's understand them.

1. Insertion Operation

Insertion means adding a new node to the linked list.

There are three common types of insertion.

A. Insertion at Beginning

Suppose the linked list is:

HEAD
 |
 v
10 ---> 20 ---> 30 ---> NULL

We want to insert 5 at the beginning.

After insertion:

HEAD
 |
 v
5 ---> 10 ---> 20 ---> 30 ---> NULL

Steps:

1. Create a new node.


2. Store 5 in the new node.


3. Set the new node's next to the current head.


4. Update head to the new node.



B. Insertion at End

Original linked list:

10 ---> 20 ---> 30 ---> NULL

Insert 40 at the end.

After insertion:

10 ---> 20 ---> 30 ---> 40 ---> NULL

Steps:

1. Create a new node.


2. Store 40 in the new node.


3. Traverse until the last node.


4. Connect the last node to the new node.


5. Set the new node's next to NULL.



C. Insertion at Specific Position

Original linked list:

10 ---> 20 ---> 40 ---> NULL

Insert 30 at position 3.

After insertion:

10 ---> 20 ---> 30 ---> 40 ---> NULL

Steps:

1. Create a new node.


2. Traverse to the node before the required position.


3. Set the new node's next to the next node.


4. Connect the previous node to the new node.



2. Deletion Operation

Deletion means removing an existing node from the linked list.

There are three common types.

A. Deletion at Beginning

Original:

10 ---> 20 ---> 30 ---> NULL

After deleting 10:

20 ---> 30 ---> NULL

Steps:

1. Check whether the list is empty.


2. Store the current head.


3. Move head to the next node.


4. Delete the old first node.



B. Deletion at End

Original:

10 ---> 20 ---> 30 ---> NULL

After deleting 30:

10 ---> 20 ---> NULL

Steps:

1. Traverse to the second-last node.


2. Set its next to NULL.


3. Remove the last node.



C. Deletion at Specific Position

Original:

10 ---> 20 ---> 30 ---> 40 ---> NULL

Delete the node at position 3.

After deletion:

10 ---> 20 ---> 40 ---> NULL

Steps:

1. Traverse to the node before the required position.


2. Connect it to the node after the deleted node.


3. Remove the deleted node.



3. Traversal Operation

Traversal means visiting and displaying every node in a linked list.

Example:

10 ---> 20 ---> 30 ---> NULL

Output:

10 20 30

Steps:

1. Start from the head.


2. Display the current node's data.


3. Move to the next node.


4. Repeat until NULL is reached.



4. Searching Operation

Searching means finding a particular element in a linked list.

Example:

10 ---> 20 ---> 30 ---> 40 ---> NULL

Search for 30.

Output:

Element found at position 3.

Steps:

1. Start from the head.


2. Compare the current node's data with the required value.


3. If both are equal, the element is found.


4. Otherwise, move to the next node.


5. If NULL is reached, the element is not found.



5. Updating Operation

Updating means changing the value of an existing node.

Example:

Original:

10 ---> 20 ---> 30 ---> NULL

Update 20 to 25.

After updating:

10 ---> 25 ---> 30 ---> NULL


---

2.4.3 Circular Linked List

Definition:

A Circular Linked List is a type of linked list in which the last node points back to the first node instead of pointing to NULL.

In a circular linked list, there is no NULL at the end.

Diagram

+-----------------------------+
       |                             |
       v                             |
HEAD -> 10 ---> 20 ---> 30 ---> 40 --+

Here:

Head points to the first node.

Every node points to the next node.

The last node points back to the first node.


Characteristics

1. The last node points to the first node.


2. No node points to NULL in a non-empty circular list.


3. Traversal can continue repeatedly.


4. It can be traversed starting from any node.


5. It is useful for repeated processing.



Advantages

Continuous traversal is possible.

Useful for circular scheduling.

Easy to move from the last node to the first node.


Disadvantages

Implementation is more complex.

Care is required during traversal to avoid infinite loops.

Insertion and deletion require careful pointer management.


Applications

Round Robin CPU scheduling.

Multiplayer games.

Circular playlists.

Traffic light systems.



---

2.4.4 Operations on a Circular Linked List

The main operations are:

1. Insertion


2. Deletion


3. Traversal


4. Searching



1. Insertion Operation

A. Insertion at Beginning

Original:

HEAD
 |
 v
10 ---> 20 ---> 30
^               |
|_______________|

Insert 5 at the beginning.

After insertion:

HEAD
 |
 v
5 ---> 10 ---> 20 ---> 30
^                      |
|______________________|

Steps:

1. Create a new node.


2. If the list is empty, point the new node to itself.


3. Otherwise, find the last node.


4. Set the new node's next to the current head.


5. Set the last node's next to the new node.


6. Update head to the new node.



B. Insertion at End

Original:

10 ---> 20 ---> 30
^               |
|_______________|

Insert 40 at the end.

After insertion:

10 ---> 20 ---> 30 ---> 40
^                       |
|_______________________|

Steps:

1. Create a new node.


2. Traverse to the last node.


3. Connect the last node to the new node.


4. Set the new node's next to head.



2. Deletion Operation

A. Deletion at Beginning

Original:

10 ---> 20 ---> 30
^               |
|_______________|

After deleting 10:

HEAD
 |
 v
20 ---> 30
^       |
|_______|

Steps:

1. Check whether the list is empty.


2. Find the last node.


3. Move head to the second node.


4. Update the last node's next to the new head.


5. Delete the old first node.



B. Deletion at End

Original:

10 ---> 20 ---> 30
^               |
|_______________|

After deleting 30:

10 ---> 20
^       |
|_______|

Steps:

1. Traverse to the second-last node.


2. Set its next to head.


3. Delete the last node.



3. Traversal Operation

Traversal means displaying all nodes of the circular linked list.

Example:

10 ---> 20 ---> 30
^               |
|_______________|

Output:

10 20 30

Important: In a circular linked list, we stop traversal when we reach the starting node again, not when we reach NULL.

4. Searching Operation

Searching means finding a particular value in a circular linked list.

Example:

10 ---> 20 ---> 30 ---> 40
^                       |
|_______________________|

Search for 30.

Output:

Element found.

Steps:

1. Start from the head.


2. Compare the current node's data with the required value.


3. If matched, the element is found.


4. Otherwise, move to the next node.


5. Stop when the starting node is reached again.




---

2.4.5 Doubly Linked List

Definition:

A Doubly Linked List is a type of linked list in which each node contains three parts: a pointer to the previous node, data, and a pointer to the next node.

It allows traversal in both forward and backward directions.

Structure of a Node

+----------+--------+----------+
| PREVIOUS |  DATA  |   NEXT   |
+----------+--------+----------+

Diagram

NULL <--- 10 <----> 20 <----> 30 ---> NULL

More detailed representation:

+------+------+------+
NULL <-| PREV |  10  | NEXT |<---->
       +------+------+------+

       +------+------+------+
<----->| PREV |  20  | NEXT |<---->
       +------+------+------+

       +------+------+------+
<----->| PREV |  30  | NEXT |-> NULL
       +------+------+------+

Characteristics

1. Each node contains three parts.


2. Traversal is possible in both directions.


3. The first node's previous pointer is NULL.


4. The last node's next pointer is NULL.


5. It requires more memory than a singly linked list.



Advantages

Forward and backward traversal is possible.

Insertion and deletion are easier when the target node is known.

Useful for navigation systems.


Disadvantages

Requires extra memory for the previous pointer.

Implementation is more complex.

Pointer management is more difficult.


Applications

Browser back and forward navigation.

Music and video playlists.

Undo and redo operations.

Image viewers.

Navigation systems.



---

2.4.6 Operations on a Doubly Linked List

The main operations are:

1. Insertion


2. Deletion


3. Traversal (Forward and Backward)


4. Searching


5. Updating



1. Insertion Operation

A. Insertion at Beginning

Original:

NULL <--- 10 <----> 20 <----> 30 ---> NULL

Insert 5 at the beginning.

After insertion:

NULL <--- 5 <----> 10 <----> 20 <----> 30 ---> NULL

Steps:

1. Create a new node.


2. Set the new node's next to head.


3. Set the old head's previous to the new node.


4. Set the new node's previous to NULL.


5. Update head to the new node.



B. Insertion at End

Original:

NULL <--- 10 <----> 20 <----> 30 ---> NULL

Insert 40 at the end.

After insertion:

NULL <--- 10 <----> 20 <----> 30 <----> 40 ---> NULL

Steps:

1. Create a new node.


2. Traverse to the last node.


3. Set the last node's next to the new node.


4. Set the new node's previous to the last node.


5. Set the new node's next to NULL.



C. Insertion at Specific Position

Original:

10 <----> 20 <----> 40

Insert 30 at position 3.

After insertion:

10 <----> 20 <----> 30 <----> 40

Steps:

1. Create a new node.


2. Traverse to the required position.


3. Connect the new node's previous pointer to the previous node.


4. Connect its next pointer to the next node.


5. Update the previous and next pointers of neighboring nodes.



2. Deletion Operation

A. Deletion at Beginning

Original:

NULL <--- 10 <----> 20 <----> 30 ---> NULL

After deleting 10:

NULL <--- 20 <----> 30 ---> NULL

Steps:

1. Check whether the list is empty.


2. Move head to the next node.


3. Set the new head's previous pointer to NULL.


4. Delete the old first node.



B. Deletion at End

Original:

NULL <--- 10 <----> 20 <----> 30 ---> NULL

After deleting 30:

NULL <--- 10 <----> 20 ---> NULL

Steps:

1. Traverse to the last node.


2. Move to the previous node.


3. Set its next pointer to NULL.


4. Delete the last node.



C. Deletion at Specific Position

Original:

10 <----> 20 <----> 30 <----> 40

Delete 30.

After deletion:

10 <----> 20 <----> 40

Steps:

1. Traverse to the node to be deleted.


2. Connect its previous node to its next node.


3. Connect its next node to its previous node.


4. Delete the selected node.



3. Traversal Operation

Doubly linked lists support two types of traversal.

A. Forward Traversal

Move from the first node to the last node using the next pointer.

Example:

10 <----> 20 <----> 30 <----> 40

Output:

10 20 30 40

B. Backward Traversal

Move from the last node to the first node using the previous pointer.

Output:

40 30 20 10

4. Searching Operation

Searching means finding a particular element in a doubly linked list.

Example:

10 <----> 20 <----> 30 <----> 40

Search for 30.

Output:

Element found at position 3.

5. Updating Operation

Updating means changing the value of an existing node.

Original:

10 <----> 20 <----> 30

Update 20 to 25.

After updating:

10 <----> 25 <----> 30


---

3. Difference Between Three Types of Linked Lists

This is an important question for examinations.

Features	Singly Linked List	Circular Linked List	Doubly Linked List

Pointers	One	One	Two
Traversal	Forward	Circular/forward	Forward and backward
Last node	Points to NULL	Points to first node	Points to NULL
Memory	Less	Less	More
Complexity	Simple	Moderate	More complex
Previous pointer	No	No	Yes
Application	Stack	Round Robin	Browser navigation


Visual Difference

1. Singly Linked List

10 ---> 20 ---> 30 ---> NULL

2. Circular Linked List

10 ---> 20 ---> 30
^               |
|_______________|

3. Doubly Linked List

NULL <--- 10 <----> 20 <----> 30 ---> NULL


---

4. Important Time Complexity of Linked List Operations

Time complexity tells us how much time an operation takes as the number of nodes increases.

Operation	Singly Linked List	Doubly Linked List

Insertion at beginning	O(1)	O(1)
Insertion at end	O(n)*	O(n)*
Deletion at beginning	O(1)	O(1)
Deletion at end	O(n)	O(n)
Searching	O(n)	O(n)
Traversal	O(n)	O(n)
Access by position	O(n)	O(n)


Insertion at the end can be O(1) if a tail pointer is maintained.

For a circular linked list, operations have similar complexity to a singly linked list when implemented without a tail pointer.


---

5. Simple Python Programs for Linked Lists

Since you are learning DSA using Python, let's understand the practical implementation.

Program 1: Singly Linked List (All Basic Operations)

This program demonstrates:

Insertion at beginning.

Insertion at end.

Deletion at beginning.

Deletion at end.

Display.

Searching.


class Node:
    def __init__(self, data):
        self.data = data
        self.next = None


class LinkedList:
    def __init__(self):
        self.head = None

    # Insert at beginning
    def insert_begin(self, data):
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    # Insert at end
    def insert_end(self, data):
        new_node = Node(data)

        if self.head is None:
            self.head = new_node
            return

        temp = self.head

        while temp.next:
            temp = temp.next

        temp.next = new_node

    # Delete at beginning
    def delete_begin(self):
        if self.head is None:
            print("List is empty")
            return

        self.head = self.head.next

    # Delete at end
    def delete_end(self):
        if self.head is None:
            print("List is empty")
            return

        if self.head.next is None:
            self.head = None
            return

        temp = self.head

        while temp.next.next:
            temp = temp.next

        temp.next = None

    # Display
    def display(self):
        temp = self.head

        while temp:
            print(temp.data, end=" -> ")
            temp = temp.next

        print("NULL")

    # Search
    def search(self, value):
        temp = self.head
        position = 1

        while temp:
            if temp.data == value:
                print("Element found at position", position)
                return

            temp = temp.next
            position += 1

        print("Element not found")


# Main Program
ll = LinkedList()

ll.insert_end(10)
ll.insert_end(20)
ll.insert_end(30)

print("Original Linked List:")
ll.display()

ll.insert_begin(5)

print("After Insertion:")
ll.display()

ll.delete_begin()

print("After Deletion:")
ll.display()

ll.search(20)

Output:

Original Linked List:
10 -> 20 -> 30 -> NULL

After Insertion:
5 -> 10 -> 20 -> 30 -> NULL

After Deletion:
10 -> 20 -> 30 -> NULL

Element found at position 2


---

6. Important Questions for Your Examination

Prepare these questions from Unit 2.

Short Answer Questions (2 Marks)

1. Define Linked List.


2. What is a node?


3. What is a pointer?


4. What is a Head pointer?


5. Define Singly Linked List.


6. Define Circular Linked List.


7. Define Doubly Linked List.


8. What is dynamic memory allocation?


9. What is traversal?


10. Write two applications of linked lists.



Medium Answer Questions (4–5 Marks)

1. Explain memory allocation in a linked list.


2. Explain different types of linked lists with diagrams.


3. Explain insertion and deletion operations in a singly linked list.


4. Explain circular linked lists with their advantages and disadvantages.


5. Explain operations on a doubly linked list.


6. Differentiate between arrays and linked lists.


7. Differentiate between singly and doubly linked lists.



Long Answer Questions (8–10 Marks)

1. Explain linked lists and their types with suitable diagrams.


2. Explain all operations on a singly linked list with examples.


3. Explain insertion and deletion operations in a circular linked list.


4. Explain doubly linked lists and their operations with diagrams.


5. Compare singly, circular and doubly linked lists.




---

7. Quick Revision – Remember These Points

Topic	Important Point

Linked List	Collection of connected nodes
Node	Data + Pointer
Head	First node
NULL	End of a normal linked list
Singly Linked List	One pointer (Next)
Circular Linked List	Last node points to first node
Doubly Linked List	Previous + Data + Next
Insertion	Adding a new node
Deletion	Removing an existing node
Traversal	Visiting all nodes
Searching	Finding an element
Updating	Changing an existing value


My suggestion for DSA preparation: First understand the three linked-list diagrams properly. Then practise insertion, deletion and traversal operations by drawing the pointer changes on paper. These concepts will make implementing linked lists in Python much easier.
