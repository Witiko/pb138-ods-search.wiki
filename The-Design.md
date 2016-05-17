The project consists of three packages:

  * `common`,
  * `cli`, and
  * `gui`.

To fully qualify the names of the packages, prefix them with `cz.muni.fi.pb138`. We will omit the fully qualified names here for the sake of brevity.

# The `common` package
As the name suggests, the `common` package contains the common code that is shared among the packages. This code implements routines for performing text search within Open Document Spreadsheet files. These routines are encapsulated in the class `common.OdsFinder` that implements the class `common.Queriable<common.Cell>`.

# The `cli` package
The `cli` package implements the command-line interface of the program. Its `cli.Main` class receives arguments from the command-line, runs the corresponding routines from within the `common` package and returns the result to the standard output in a text format.

# The `gui` package
The `gui` package implements the graphical user interface of the program. It is implemented via the Swing library. Like in the case of the `cli` package, the user input is transformed into a sequence of calls within the `common` package, and then reported to the user through the interface.

![An early version of the Swing GUI of the program](gui.png)
