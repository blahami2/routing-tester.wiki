# Dataset
- Generate dataset (see [dataset](https://github.com/blahami2/routing-tester/wiki/Generating-test-dataset))
- Load dataset
```java
InputDAO inputDAO = new FileInputDAO();
Input input = inputDAO.loadInput( new FileDataSource( new File( "dataset_cz_length.txt" ) ) );
        ComparatorController controller = new ComparatorController( loadProperties(), input, new ObjectBasedSaraRunner(), new ObjectBasedDijkstraRunner() );
        controller.run();
```

# Properties
- Load properties
    - Properties define access to data

## Example
```
driver=org.sqlite.JDBC
url=jdbc:sqlite:C:\\Path\\To\\Sqlite\\Database\\cr.sqlite
spatialite_path=C:/Path/To/ModSpatialiteSqliteExtension/mod_spatialite.dll
```

# Run
- Select runners or implement your own (see [runners](https://github.com/blahami2/routing-tester/wiki/Comparing-algorithms#runner))
- Call controller
```java
ComparatorController controller = new ComparatorController( loadProperties(), input, new ObjectBasedSaraRunner(), new ObjectBasedDijkstraRunner() );
controller.run();
```

# Runner
- Implement `ComparatorController.Runner` interface
```java
public interface Runner {
    void prepare( Properties connectionProperties ) throws IOException;
    boolean run( Input input, TimeMeasurement routeTime );
}
```
- `prepare`
    - prepares graph and algorithm
    - ignored when measuring performance
- `run`
    - runs on the given input