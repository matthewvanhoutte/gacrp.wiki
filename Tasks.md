|Task Number|Description|
|****|****|
|Test|Test typing|

## To Do:
3. Concatenate based on sessionId
   1. Need to decide what we want to do with column values (add, max, min?) - May be best to do this after processing column data types first.
   2. Need to decide how to deal with location. What granularity to go to. Just do it at subcontinent?
5. Stick through ML model to get a base
6. Read kernels for ideas
7. Think of ways to deal with heavily biased data - target column is 99% 0 and 1% data
8. Develop Tableau dashboard
9. Look for outliers (plot target column)
10. Decide on best features and datapoints. For factor variables with high cardinality (lots of categories), there is a method to replace this with a count of how many times each values. A popularity column. This will reduce the amount of data.

11. Identify and run suitable ML models
12. Aggregate scores for each person

## Completed:
1. Look at distributions of every column and manipulate accordingly (look at potential groupings). The column types need to be adjusted to cope with this. For example character columns need to be adjusted.
2. Create a table of the number of unique values in each column
4. Process columns into correct data types and group them where necessary
   * Try