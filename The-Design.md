The project consists of three packages: `common`, `cli`, and `gui`. To fully qualify the names of the packages, prefix them with `cz.muni.fi.pb138`. We will omit the fully qualified names here for the sake of brevity.

# The `common` package
This package contain classes and interfaces that represent an Open Document Spreadsheet. Cells can be retrieved from a spreadsheet using fixed string queries or coordinates via the `Spreadsheet` interface. This interface is implemented by the `SpreadsheetImpl` class.

There are three additional classes within the `common` package:

  * `DummySpreadSheetImpl`,
  * `SpreadSheetImplException`, and
  * `XPathVariableResolverImpl`.

`DummySpreadSheetImpl` is a placeholder implementation of the `SpreadSheet` interface that was used for the development of the `cli` and `gui` packages when  the `SpreadSheetImpl` class has not yet been implemented. `SpreadSheetImplException` is an umbrella class for exceptions thrown during the construction of a `SpreadSheetImpl` instance . `XPathVariableResolverImpl` is a helper class that provides mapping from XPath variables to Java variables for the XPath processor.

# The `cli` package
The `cli` package implements the command-line interface of the program. Its `cli.Main` class receives arguments from the command-line, runs the corresponding queries on the input spreadsheets, and returns the result to the standard output in a text format.

the package is implemented using Apache Commons CLI library to parse command-line arguments and generate basic usage and help information. GNU-like option syntax is used:

    usage: java -cp pb138-ods-search.jar [-h] [-i] [-s <arg>] [-x] [FILE]...
       -h,--help             Help
       -i,--case-sensitive   Use case sensitive search
       -s,--string <arg>     String to be used for search
       -x,--exact-match      Use exact match search

# The `gui` package
The `gui` package implements the graphical user interface of the program, which is implemented via the Swing library. Like in the case of the `cli` package, queries are ran on the input spreadsheets, and then reported to the user through the interface.

![An early version of the Swing GUI of the program](gui.png)
