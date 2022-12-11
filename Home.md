# Bucket Sort in Java

Bucket sort is a sorting technique in which elements are first uniformly divided into several groups called buckets. After that, elements are sorted by any sorting algorithm, and finally, it gathered the elements in a sorted manner. In this section, we will learn how bucket sort works, its algorithm, complexity, example, and its implementation in a Java program.

# Bucket Sort

Bucket sort or bin sort is a sorting algorithm that works by distributing the elements into a number of buckets, homogenously. Each bucket is then sorted individually. In order to sort the bucket, we use the sort() method of the Arrays class. 

# The basic idea to perform the bucket sort is:

* Partition the range into a fixed number of buckets.
* Toss each element into its appropriate bucket.
* Sort each bucket individually using insertion sort.
* Concatenate all the sorted buckets.

# Pros

* It is asymptotically fast because of uniform distribution.
* It reduces the number of comparisons.
* It is fast in comparison to bubble sort.

# Cons

* It is not an in-place sorting because we need some extra space to sort the buckets.
* It may or may not be the stable sorting algorithm.
* It is not useful if we have large array because it increases the cost.

# Algorithm

Bucket Sort(A[])

1. Let B[0….n-1] be a new array
2. n=length[A]
3. for i=0 to n-1
4. make B[i] an empty list
5. for i=1 to n
6. do insert A[i] into list B[n a[i]]
7. for i=0 to n-1
8. do sort list B[i] with insertion-sort
9. Concatenate lists B[0], B[1],..……, B[n-1] together in order

# Time Complexity

Worst Case   | O(n2)
Best Case    | O(n+k)
Average Case | O(n+k)

# Bucket Sort Example

Sort the following array in ascending order by using the bucket sort.

arr[]=22, 45, 12, 8, 10, 6, 72, 81, 33, 18, 50, 14

Total number of elements in the given array (N) = 12

Max element in array = 81

Min element in array = 6

![image](https://user-images.githubusercontent.com/116454472/206922208-95f8db0f-2ce4-4b4c-8c06-85f22819982f.png)

We need 10 buckets to sort the array. Suppose, these 10 buckets are represented as B. After that, we need to find a divider that will be used to put the elements in the bucket. In order to determine the divider, we use the following formula:

![image](https://user-images.githubusercontent.com/116454472/206922224-4087efb5-079b-4f1a-b2fd-546fc9a9fd66.png)

Let's put the values in the above formula, we get:

![bucket-sort-in-java3](https://user-images.githubusercontent.com/116454472/206922247-8514725b-ed08-4ddd-a86e-4349723c0206.png)

Hence, bucket = 10, divider = 9

Let's put the element arr[i] in the correct bucket, we will use the following formula:


![image](https://user-images.githubusercontent.com/116454472/206922299-c07a42df-b960-489b-bc8d-2d26083c1f6c.png)

Let's see how it works by putting elements in the buckets. We will start from the first index.

**For i=0:**

![image](https://user-images.githubusercontent.com/116454472/206922309-9eb583d5-48c1-4a7d-8a80-f670fbdc4b14.png)

We will insert the zeroth element (22) in the 2nd bucket and increment the array index (i) by 1.

**For i=1:**

![image](https://user-images.githubusercontent.com/116454472/206922324-65da38bb-4bc2-4b56-b5b4-b7cc0444c78b.png)

We will insert the first element (45) in the 5th bucket and increment the array index (i) by 1.

**For i=2:**

![image](https://user-images.githubusercontent.com/116454472/206922361-f8982274-14e5-4f60-9e3a-27ea9d4f9ddb.png)

We will insert the second element (12) in the 1st bucket and increment the array index (i) by 1.

**For i=3:**

![image](https://user-images.githubusercontent.com/116454472/206922368-f80ba5c6-476e-481e-ad8e-be3830991b37.png)

We will insert the third element (8) in the 0th bucket and increment the array index (i) by 1.

**For i=4:**

![image](https://user-images.githubusercontent.com/116454472/206922373-394eee9a-723e-4eed-9e9c-de94731036d4.png)

We will insert the fourth element (10) in the 1st bucket and increment the array index (i) by 1.

**For i=5:**

![image](https://user-images.githubusercontent.com/116454472/206922389-018dc454-44ec-4627-9104-405061aa9145.png)

We will insert the fifth element (6) in the 0th bucket and increment the array index (i) by 1.

**For i=6:**

![image](https://user-images.githubusercontent.com/116454472/206922395-67ed99e9-c495-45db-8e15-bba024bfcd01.png)

We will insert the sixth element (72) in the 8th bucket and increment the array index (i) by 1.

**For i=7:**

![image](https://user-images.githubusercontent.com/116454472/206922418-b424b68d-9b5c-428a-ad16-d351f4d8a5bc.png)

We will insert the seventh elements (81) in the 8th bucket and increment the array index (i) by 1.

**For i=8:**

![image](https://user-images.githubusercontent.com/116454472/206922430-f7210e5f-4093-4d65-bff2-a9a7a0ec6fb0.png)

We will insert the eighth element (33) in the 3rd bucket and increment the array index (i) by 1.

**For i=9:**

![image](https://user-images.githubusercontent.com/116454472/206922446-d7c61d1a-9768-46e4-87eb-ac4381cb7fc5.png)

We will insert the ninth elements (18) in the 2nd bucket and increment the array index (i) by 1.

**For i=10:**

![image](https://user-images.githubusercontent.com/116454472/206922459-d66349d3-be8e-47ec-bf05-ad7b74f9a2e3.png)

We will insert the tenth elements (50) in the 5th bucket and increment the array index (i) by 1.

**For i=11:**

![image](https://user-images.githubusercontent.com/116454472/206922470-4c64eda6-7faf-42ab-98e9-5893874ad796.png)

We will insert the eleventh elements (14) in the 1st bucket and increment the array index (i) by 1.

![image](https://user-images.githubusercontent.com/116454472/206922507-3cff54cd-32fa-4038-92c8-d8c114fa3c37.png)

Now, will perform insertion sort on the individual buckets to sort the elements. Let's start from the first bucket (0th).

Is ? Yes, swap their positions.

![image](https://user-images.githubusercontent.com/116454472/206922521-6a94e55e-b3b4-4af7-bb82-6c9bc29f3de8.png)

Now, move to the next bucket (1st) and compare each element to the other.

Is ? Yes, swap their positions and compare the next pair. Is ? No, elements are already in a sorted manner, so we will not swap their positions.

![image](https://user-images.githubusercontent.com/116454472/206922540-5e5255a0-5115-4d18-952e-c8b4ed6b9860.png)

Now, move to the next bucket (2nd) and compare their elements.

Is ? Yes, swap their positions.

![image](https://user-images.githubusercontent.com/116454472/206922549-606ad938-e40b-4a00-a1d2-a935ce31d773.png)

Now, we will move to the next bucket. Here, a point to note that the bucket that has only one element is already sorted and the bucket that has no element, we will skip them. Therefore, we will move to the fifth bucket and compare their elements.

Is ? No, elements are already sorted. Similarly, trace the buckets until we reach the last bucket. So, we will stop here as we have got a sorted array.

![image](https://user-images.githubusercontent.com/116454472/206922568-11509a73-921e-41a9-aabe-a7dd2d21bed6.png)

At last, we will take out all the elements from each bucket. Therefore, we get a sorted array.

![image](https://user-images.githubusercontent.com/116454472/206922576-85db3baa-996b-4ef8-adf0-780c855ccfd2.png)

We have understood the logic of the bucket sort. Let's implement the logic in a [Java](https://www.javatpoint.com/java-tutorial)
program and perform bucket sorting over an array.

# Bucket Sort Java Program

**BucketSortExample1.java**

import java.util.*;

public class BucketSortExample1 {
    //user-defined method to sort array  
    private static void binSort(int[] array, int bucketSize) {
    //creating a list of buckets for storing lists
        List<Integer>[] buckets = new List[bucketSize];
    // Linked list with each bucket array index
    // as there may be hash collision
        for (int i = 0; i < bucketSize; i++) {
            buckets[i] = new LinkedList<>();
        }
    //calculate the hash and assigns elements to the proper bucket
        for (int num : array) {
            buckets[hash(num, bucketSize)].add(num);
        }
    //iterate over the buckets and sorts the elements
        for (List<Integer> bucket : buckets) {
    //sorts the bucket
            Collections.sort(bucket);
        }
        int index = 0;
    //gethered the buckets after sorting
        for (List<Integer> bucket : buckets) {
            for (int num : bucket) {
                array[index++] = num;
            }
        }
    }
    //distributing elements
    private static int hash(int num, int bucketSize) {
        return num / bucketSize;
    }
    public static void main(String args[]) {
    //array to be sort
        int[] array = {22, 45, 12, 8, 10, 6, 72, 81, 33, 18, 50, 14, 55, 0, 12, 55};
        System.out.println("Unsorted Array: " + Arrays.toString(array));
    //calling the user-defined method to sort the array
        binSort(array, 10);
        System.out.println("Sorted Array: " + Arrays.toString(array));
    }
}

**Output:**

Unsorted Array: [22, 45, 12, 8, 10, 6, 72, 81, 33, 18, 50, 14, 55, 0, 12, 55]
Sorted Array: [0, 6, 8, 10, 12, 12, 14, 18, 22, 33, 45, 50, 55, 55, 72, 81]

Let's create another Java program that generates array elements randomly and sorts them by using bucket sort.

**BucketSortExample2.java**

import java.util.*;

public class BucketSortExample2{
    //user-defined method that sorts the array elements
    static int[] bucketSort(int[] array, int maxValue) {
    //creating buckets array
        int[] Bucket = new int[maxValue + 1];
    //creating an array for storing the sorted elements
        int[] sorted_array = new int[array.length];
        for (int i = 0; i < array.length; i++)
            Bucket[array[i]]++;
        int outPos = 0;
        for (int i = 0; i < Bucket.length; i++)
            for (int j = 0; j < Bucket[i]; j++)
                sorted_array[outPos++] = i;
    //returns sorted array
        return sorted_array;
    }
    //method that prins the array elements
    static void printArray(int[] sorted_array) {
        for (int i = 0; i < sorted_array.length; i++)
            System.out.print(sorted_array[i] + " ");
    }
    //method finds the maximum elements of the array and returns the same
    static int maxValue(int[] array) {
        int maxValue = 0;
        for (int i = 0; i < array.length; i++)
            if (array[i] > maxValue)
                maxValue = array[i];
        return maxValue;
    }
    //driver code
    public static void main(String args[]) {
        System.out.println("Sorted array after performing bucket sort:");
        Random random = new Random();
    //the number of elements to be randomly generate
        int N = 12;
    //creating an array of randomly generated numbers (N)
        int[] array = new int[N];
        for (int i = 0; i < N; i++)
    //generates random numbers within specified range i.e. 40
            array[i] = Math.abs(random.nextInt(40));
    //determines the maximum value in the array
        int maxValue = maxValue(array);
        System.out.println("\nUn-sorted Array: ");
    //prints un-sorted array
        printArray(array);
        System.out.println("\nSorted Array: ");
    //prints sorted array
        printArray(bucketSort(array, maxValue));
    }
}

**Output:**

Sorted array after performing bucket sort:

Un-sorted Array: 
16, 1, 0, 6, 14, 4, 22, 19, 37, 34, 17, 39
Sorted Array: 
0, 1, 4, 6, 14, 16, 17, 19, 22, 34, 37, 39

# Bucket Sort - Important points to remember

1) Bucket Sort is also known as bin sort because you create bins or buckets to sort inputs.

2) Bucket sort is only useful when the input is uniformly distributed over a range like coins, numbers 1 to 100, etc.

3) You can use a linked list or array as a bucket. The choice of data structure will affect the insertion time e.g. if you use a linked list then adding on the head could take O(1) time. You can also use hash tables as buckets.

4) The bucket sort is one of the rare O(n) sorting algorithms i.e. time complexity of Bucket sort is the liner in the best and average case and not NLogN like Quick-sort or Merge-sort

5) Bucket sort is not a stable sorting algorithm because in a stable algorithm if two input is same they retain their place in sorted order and in the bucket it depends upon how you sort the individual bucket. However, bucket sort can be made stable, known as radix sort, which we'll see in future articles.

6) You can sort the elements inside individual buckets either by recursively calling the bucket sort or using a separate sorting algorithm like insertion sort, bubble sort, or quick-sort.

7) Is bucket sort an in-place sorting algorithm? No, it's not an in-place sorting algorithm. The whole idea is that input sorts themselves as they are moved to the buckets. In the worst of the good cases (sequential values, but no repetition) the additional space needed is as big as the original array.

8) The worst-case complexity of bucket sort, when all elements will end up in the same bucket is O(n^2) because then it has to be sorted by a different sorting algorithm.

9) The space complexity of bucket sort is O(n) because even to sort sequential values, without repetition, you need an array as big as the original array.


That's all about bucket sort in Java. It's one of the interesting sorting algorithms which gives you O(n) performance in the best and average case. Bucket sort should only be used when the input is uniformly distributed over a range e.g. numbers up to 1 to 1000.

You should also remember that Bucket sort is not a stable algorithm, it's not guaranteed that equal keys on the input array will retain their places.
