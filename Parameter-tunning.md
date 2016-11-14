See [testing](https://github.com/blahami2/routing-sara/wiki/Testing)

# Code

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
