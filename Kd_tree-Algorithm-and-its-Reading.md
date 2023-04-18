**What is a K-Dimensional Tree?**
A K-Dimensional Tree (also known as K-D Tree) is a space-partitioning data structure for organizing points in a K-Dimensional space. This data structure acts similar to a binary search tree with each node representing data in the multi dimensional space.

**Why use a K-Dimensional Tree?**
The K-Dimensional Tree was first developed in 1975 by Jon Bentley. The purpose of the tree was to store spatial data with the goal of accomplishing:

Nearest neighbor search.
Range queries.
Fast look-up.
K-D Trees are capable of guaranteeing a Log2(n) depth, where n is the number of points in the set.
Since this data structure takes place in a multi-dimensional space, this data structure is incredibly useful right now. Some modern applications of a K-D Tree could range from astrophysical simulation to computer graphics to even data compression. Thanks to being similar in performance to a Binary Search Tree, this data structure also works exceedingly fast.

How it works
Insertion

A simple example to showcase the insertion into a K-Dimensional Tree, we will use a k = 2.

The points we will be adding are: (7,8), (12,3), (14,1), (4,12), (9,1), (2,7), and (10,19).


The first element inserted is (7,8). It will serve as the base node in the following K-D Tree example.

The second element inserted is (12,3). It is placed to the right leaf node of (7,8) because the X value, 12, is greater than the X value of base, 7.

The next element inserted into the K-D Tree is (14,1). At the first level, we compare the X values of the set and since 14 is greater than 7 it moves to the right of the tree. Next is the comparison between (12,3) and (14,1). Each level the comparison operator changes, which means that we will be comparing the Y value of each set. Since the Y of the inserted set is 1 which is less than 3, it is inserted to the left leaf node of (12,3).

The next set inserted is (4,12). Because the X, 4, is less than the base nodes X, which is 7, the set is inserted to the left leaf node.

The next set is (9,1). Since the X is greater than the base, it moves to the right leaf. At level 2 we compare the Y values, which is less than the current leaf, so we move to the left leaf of this node. On level 3 we restart and compare by the X value again, but if we had multiple dimensions it would moved to the next dimension. Since 9 is less than 14, we insert it to the left of this leaf node.

The next set inserted is (2,7). Since the X is less than 7 it compares to the left leaf node. As the Y value is less than 12, the second levels Y value, this set is inserted to the left of the (4,12) leaf node.

The next set inserted is (10,19). 10 is greater than 7 so it moves to the right leaf node. Additionally, 19 is greater than the second levels Y, so it it inserted to the right leaf node.
We can see that the depth is equivalent to 3, which is also Log2(n) of the current K-D Tree. On a plotted 2 dimensional graph the following K-D Tree will be the equivalent to:


In the case we are given a duplicate value for the level (such as the X of the current leaf node is 10 and the insertion data X is also 10) we will insert move to the right leaf node of the current node.

Search

Since this data structure is based on a Binary Search Tree, the search function acts similarly.


Based on the above example, lets say we are searching for the point (14,1). We begin at the base node and compare the X values in the sets. Since 14 is greater than 7 we move to the next level and compare the Y values at the given data set. Since 1 is less than 3, we can move to the left child node. Since the X values are the same then we are able to compare Y values. As every element in the set is equal, we can confirm that this point is the correct point we have been searching for.

In the case that the value comparing is the same (lets say the X) and the other value is different (lets say the Y), we will move to the right node as that is the node we send duplicates.

Remove

Similar to a Binary Search Tree, to delete a node in a K-Dimensional Tree we must search the tree recursively. Once found, however, there are a variety of ways we must handle the deletion.

In the scenario that the node is deleted and contains no leaf nodes branching off of it, we may simply delete the node.
In the chance that the node contains a right child that is not NULL:

Lets say that we wish to delete the point (12,3) in the above data set, but it contains children on both side.

The first step as stated above will be checking to see if the right child is not NULL. Since we see that it contains (10,19), we must then search for the minimum node that is a child of this point.

Since (15,7) is the minimum point out of (10,19), we are capable of replacing the value deleted with this value.

Finally, we can delete the minimum point in the K-D Tree as it is no longer needed.
3. On the chance that the right child is NULL, but the left child is not, we may repeat similar steps as stated above, but finding the minimum of the left subtree.

Find minimum

The concepts of searching for the minimum value in a K-Dimensional Tree is similar to that of a Binary Search Tree. We continue to iterate to the left subtree until we reach the minimum point. Suppose we are trying to find the minimum point in the above K-D Tree.
We would recursively iterate left until we reached the smallest point in the Tree. It may not be on the deepest level, but it contains the smallest point on the kth dimensional plane. Here below are the reading of Kd Tree Algorithm

![image](https://user-images.githubusercontent.com/98067220/232661731-33aa8b4b-961e-402d-9d7a-90c6b3569c05.png)

![image](https://user-images.githubusercontent.com/98067220/232661808-a63e9e66-97b4-4ccd-9895-cfd4c560ab25.png)


