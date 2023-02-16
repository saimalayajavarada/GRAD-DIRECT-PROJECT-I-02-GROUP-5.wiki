## Ball Tree Algorithm
To address the inefficiencies of KD Trees in higher dimensions, the ball tree data structure was developed. Where KD trees partition data along Cartesian axes, ball trees partition data in a series of nesting hyper-spheres. This makes tree construction more costly than that of the KD tree, but results in a data structure which can be very efficient on highly structured data, even in very high dimensions.

![image](https://user-images.githubusercontent.com/98067220/219504480-1e2f6637-f268-4218-a043-e3becdd0907e.png)

With this setup, a single distance calculation between a test point and the centroid is sufficient to determine a lower and upper bound on the distance to all points within the node. Because of the spherical geometry of the ball tree nodes, it can out-perform a KD-tree in high dimensions, though the actual performance is highly dependent on the structure of the training data. In scikit-learn, ball-tree-based neighbors searches are specified using the keyword algorithm = 'ball_tree', and are computed using the class [BallTree](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.BallTree.html#sklearn.neighbors.BallTree).

## Readings of Ball Tree Algorithm
![image](https://user-images.githubusercontent.com/98067220/219505893-d491e910-668f-479d-bbe8-6242db6fe2fd.png)
![image](https://user-images.githubusercontent.com/98067220/219505730-c979d1c8-59fc-4731-84f0-740180513f21.png)

