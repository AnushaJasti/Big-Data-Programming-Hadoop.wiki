## Part 1 
### Objective : 
Counting the frequency of words in a given input file using MapReduceAlgorithm.

### Procedure : 
* We have WordCount Class, and there will be two min functions namely a Mapper and a Reducer function. The Mapper function takes the input file and converts it to key value pairs. The Reducer function, the count for the words are given as output.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/1.JPG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/Input%201.JPG?raw=true)

### Output : 

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/Output%201.JPG?raw=true)

***
## Part 2
### Objective : 
Counting the frequency of odd and even numbers in a given input file using MapReduceAlgorithm.

### Procedure : 
* The two main functions are Mapper and Reducer function. We just add a piece of code to the previous mapper function to find whether the number is an even number or an odd number. The key value pairs are formed. The count is given as the final output.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/2.jpg?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/Input%202.JPG?raw=true)

### Output : 

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/Output%202.JPG?raw=true)


***

## Part 3 (Bonus)
### Objective : 
Counting the frequency of characters in the given input file.

### Procedure : 
* The two main functions are Mapper and Reducer function. This is similar to the part 1, but here we count the individual characters. The key value pairs are formed for each character. The count is for characters are given as output.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/3.JPG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/Input%203.JPG?raw=true)

### Output : 
![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP2/Documentation/Output%203.JPG?raw=true)