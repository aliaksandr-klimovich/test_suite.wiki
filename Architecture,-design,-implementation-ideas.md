## Tech. to use

DB:

1. SQLite
2. Redis, Cassandra, Neo4j

Any no-SQL DB is preferable (2)

Back: 

* Django
* Flask
* CherryPy

Front:

* Bootsrap

## Overall ideas

Project:

- Container for its related entities with their configuration.
- Has custom attributes.
- Can contain suite(s).
- Can contain test(s) without any suite. (need?)
- Contains test template configuration: fields visibility.
- Contains test result configuration: fields visibility.

Test (case):

- Contains test to run, e.g. its attributes, description, steps, expected outcome, etc.
- Independent item, even from project.
- Has custom attributes. Their variety is independent, but visibility is configured by the project. Aka description, steps, expected outcome, tags, type, status, etc.
- Obligatory attribute(s) (cannot be removed): test ID.
- Shall not contain run attributes like lib. version, env. version, etc.
- May have hidden attributes: _projects, _suites

Suite:

- Tests container to group, sort tests.
- Has custom attributes, like env. attributes where tests to run, specifics, etc.
- Has tree structure.

Run:

- Results of test(s) execution.
- Contains custom attributes.
- Each run has result (or the run is the result itself) that consists of independent test execution results.

Result:

- Test execution result from run.
- Has custom attributes. 
- Obligatory attribute(s) (cannot be removed): result ID, outcome, test ID.











