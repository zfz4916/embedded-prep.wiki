### 1.Struct
A node is divided into two parts: one is the data and the other is the address of the next node.

### 2.Creat
This program uses the head insertion method. The parameter is this new node's data and the previous node.

First, I mallocated a memeoy for my new node. To be invoked by other function, we need use the heap instead of the stack. Steak justs saving a spot for this node, if allocated it on teh steaks, the node will disappears as soon as the functions ends. And the pointor I get outside becomes a dangling pointor. So, I should use the heap.

Then, I added a check: if this node isn't created successfully, just return right away.

Finally, I used the head insertion method to add the newly created node to the linked list.

### 3.Traverse(print)
It's a simple function. Use the head node to find the first node, then check this node, If it's avaliable，output data and follow the linked list to find the next node. Then going in circles. If not, output the fault message.

### 4.Free
Create a variable to represent the current node, and at the same time create a variable to represent the next node of the incoming node. Check if the incoming parameter is valid; if it is, release the current node and make this variable represent the next node, then the next node represents the node after that. Continue until the current node is NULL.

### 5.main
Creat a head node and mallocate it a memory. If this head node is not NULL, then give this node a data and let it point to NULL. Next, call the function of 'creat', 'print', and 'free'. In the end, return 0.