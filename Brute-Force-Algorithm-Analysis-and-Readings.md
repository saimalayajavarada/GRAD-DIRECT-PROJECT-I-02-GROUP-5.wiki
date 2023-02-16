## Brute Force Algorithm
Fast computation of nearest neighbors is an active area of research in machine learning. The most naive neighbor search implementation involves the brute-force computation of distances between all pairs of points in the dataset: for N samples in D dimensions, this approach scales as :

![image](https://user-images.githubusercontent.com/98067220/219506665-0ba84fba-e8d2-4d86-93ef-54d1ec054c1f.png)

Efficient brute-force neighbors searches can be very competitive for small data samples. However, as the number of samples N grows, the brute-force approach quickly becomes infeasible. In the classes within sklearn.neighbors, brute-force neighbors searches are specified using the keyword algorithm = 'brute'.

## Reading of Brute Force Algorithm
![image](https://user-images.githubusercontent.com/98067220/219507148-5aabfa8d-2e21-48cc-9070-a603f9ace5be.png)
![image](https://user-images.githubusercontent.com/98067220/219507189-56a1456f-1e5d-478c-bb70-e2515ba3213e.png)




