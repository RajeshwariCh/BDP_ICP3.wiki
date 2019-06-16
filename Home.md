### BIG DATA PROGRAMMING 
### IN CLASS PROGRAMMING 3

### NAME : RAJESHWARI CHOLLETI
### CLASS ID : 05
***
### `OBJECTIVE :PROGRAM TO PERFORM MAP-REDUCE OPERATION USING THE CONCEPT OF MAP-REDUCE`
### IMPORT THE JAR FILES

We need to load the required Jar files 
![](https://github.com/RajeshwariCh/BDP_ICP3/blob/master/Jar%20File.PNG)

### MAPPER FUNCTION

Mapper class extends org.apache.hadoop.mapreduce.Mapper class. Mapper function converts the input Matrix into a intermediate format such that each list (i,j) has  values with M and N for all possible values of j.
![](https://github.com/RajeshwariCh/BDP_ICP3/blob/master/map.PNG)

### REDUCER FUNCTION

Reducer class, extends org.apache.hadoop.mapreduce.Reducer class. Reducer function will combine the output from Mapper function. It sorts them with respect to M and N. It then sums up the multiplication results for both M and N.
![](https://github.com/RajeshwariCh/BDP_ICP3/blob/master/reduce.PNG)

### MAIN FUNCTION

Here we are calling all the libraries and functions for the matrix multiplication.
![](https://github.com/RajeshwariCh/BDP_ICP3/blob/master/multi.PNG)

### OUTPUT

Below is the output.
![](https://github.com/RajeshwariCh/BDP_ICP3/blob/master/output.PNG)

### REFERENCES
https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/




