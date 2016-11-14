# Description

- Generator for large test datasets
- Generates approximately equally distributed inputs
- Indeterministic - requires some parameter guessing

# Code

```java
DataSetController controller = new DataSetController(
    new FileInputDAO(), // input
    new FileDataDestination( new File( "dataset_prague_time.txt" ) ), // output
    1000, // #inputs
    Distance.newInstance( 3000 ), // estimated maximal distance
    Metric.TIME // metric
);
controller.run();
```

# FAQ

## How do I determine the maximal distance?

- Guess
- Inputs are generated as random node pairs
- For each pair a distance is calculated
- Pairs are then sorted based on the distance
- Random pairs are picked and inserted into several distance buckets
- Guess maximum so that there is a real chance of finding a random pair out of all the possible pairs, which has the distance in range (0.9 x max, 1 x max)

## There is fewer than the amount of inputs I defined in the parameters

- Lower the maximal distance
- There is a limit for attempts to find an input for every bucket
- Once the limit is exceeded, the bucket is ignored in the current round
- This prevents the application from running in an infinite loop