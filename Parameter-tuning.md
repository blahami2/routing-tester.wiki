See [testing](https://github.com/blahami2/routing-sara/wiki/Testing)
# Diagram

![Parameter tuning diagram](https://github.com/blahami2/routing-tester/blob/images/images/Parameters/Parameter%20tuning.png)

# Example code

```java
// Load graph
GraphDAO graphDAO = new SqliteGraphDAO( loadProperties() );
Graph graph = graphDAO.loadGraph();
// Create default preprocessing input
PreprocessingInput DEFAULT_OPTIONS = new PreprocessingInput( 10000, 1, 0.1, 0.03, 0.6, 200, 3 );
// Define table with headers
TableBuilder<String> tableBuilder = new DoubleListTableBuilder<>();
tableBuilder.setHeaders( Arrays.asList( "cell size", "cell ratio", "core ratio", "low interval prob", "low interval lim", "#assembly runs", "#cells", "min cell", "max cell", "median cell", "avg cell", "#cut edges", "filtering[ms]", "assembly[ms]", "length[ms]", "time[ms]" ) );
// Begin testing
System.out.println( "Testing cell size..." );
for ( int cellSize = 100; cellSize < 10000; cellSize *= 2 ) {
    PreprocessingInput options = DEFAULT_OPTIONS.withCellSize( cellSize ); // set different cell size while all the other default settings remain the same
    TestRunner runner = new TestRunner( graph, options ); // create new test runner
    TestResult result = runner.runForResult(); // run and obtain result
    tableBuilder.addRow( toList( options, result ) ); // add result to the result table
}
// Continue testing for various input parameters...
// Build the result table
Table<String> table = tableBuilder.build();
TableExporter exporter = new CsvTableExporter( CsvTableExporter.Delimiter.SEMICOLON ); // create appropriate table exporter
exporter.export( new File( "testing_result.csv" ), table, str -> str ); // export the table
```

## toList helper method

```java
private List<String> toList( PreprocessingInput options, TestResult result ) {
    List<String> list = new ArrayList<>();
    list.add( Arrays.toString( options.getCellSizes() ) );
    list.add( Double.toString( options.getCellRatio() ) );
    list.add( Double.toString( options.getCoreRatio() ) );
    list.add( Double.toString( options.getLowIntervalProbability() ) );
    list.add( Double.toString( options.getLowIntervalLimit() ) );
    list.add( Integer.toString( options.getNumberOfAssemblyRuns() ) );
    list.add( Integer.toString( result.getNumberOfCells() ) );
    list.add( Integer.toString( result.getMinimalCellSize() ) );
    list.add( Integer.toString( result.getMaximalCellSize() ) );
    list.add( Integer.toString( result.getMedianCellSize() ) );
    list.add( Integer.toString( (int) result.getAverageCellSize() ) );
    list.add( Integer.toString( result.getNumberOfCutEdges() ) );
    list.add( Long.toString( result.getFilteringTime().getValue( TimeUnits.MILLISECONDS ) ) );
    list.add( Long.toString( result.getAssemblyTime().getValue( TimeUnits.MILLISECONDS ) ) );
    return list;
}
```

# More export options

## Table

- Table exporting can be seen in the example above

## Plot

- In addition to table, each parameter can be exported as a plot
- In order to do that, create a table, provide it to the plot and export, as shown on the code snippet below

### Example

```java
// Initialize the table
TableBuilder<Double> builder = new DoubleListTableBuilder<>();
builder.setHeader( 0, "Cell size" ); // set x label
builder.setHeader( 1, "#cut edges" ); // set y dataset #1 label
// builder.setHeader( 2, "time[ms]" ); // set y dataset #2 label
int rowCounter = 0;
for ( int cellSize = 100; cellSize < 10000; cellSize *= 2 ) {
    PreprocessingInput options = DEFAULT_OPTIONS.withCellSize( cellSize );
    TestRunner runner = new TestRunner( graph, options );
    TestResult result = runner.runForResult();
    builder.setCell( rowCounter, 0, (double) cellSize ); // set x cellSize
    builder.setCell( rowCounter, 1, (double) result.getNumberOfCutEdges() ); // set number of cut edges for the given cell size
    // builder.setCell( rowCounter, 2, (double) processingTime ); // set processing time or anything else as a dataset #2
    rowCounter++; 
}
// Create plot
GralPlot plot = new GralPlot( builder.build(), Function.identity() ); // create new instance with the table and a mapper from Double to Double (see TableBuilder declaration)
plot.export( new File( "graph.png" ) ); // export image into graph.png
```
