# Applied-Assignment2

Q1: **Why cant we just save the keys?** Because we also need to know the shape of the tree in other words which keys are in the same node 
which nodes are leaves and how many keys each node has. If we only save the keys we wont be able to rebuild the same tree

Q2: **How do you know if a node is a leaf when reading back?**  I save a flag (1/0) for each node when writing 1 means leaf and 0 means internal node. When loading i
read that flag and know whether to keep reading children.

====================conceptual quetions===================================

Q1: **Why is a 2-3-4 Tree a special case of B-Tree?** A 2-3-4 tree is basically just a bTree with t=2 which means the following that each node can hold between 1 and 3 keys
and between 2 and 4 children. A regular bTree lets you pick any value for t so its more general.

Q2: **How many children can a node have maximum?** 4 children max since 2*t = 2*2 = 4.

Q3: **Explain the split operation**.  When a node fills up(3 keys when t=2) we split it. The middle key gets moved up to the parent node. The left keys stay where they 
are and the right keys go into a brand new node. This keeps the tree balanced because the height only increases at the root.

Q4: **What is the time complexity of insertion?** Its o(logn). The tree height is o(logn) so we only visit o(logn) nodes. At each node we do constant work Even splits only take o(1) time each.
