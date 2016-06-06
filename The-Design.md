The project consists of three packages: `common`, `cli`, and `gui`. To fully qualify the names of the packages, prefix them with `cz.muni.fi.pb138`. We will omit the fully qualified names here for the sake of brevity.

# The `common` package
This package contain classes and interfaces that represent an Open Document Spreadsheet. Cells can be retrieved from a spreadsheet using fixed string queries or coordinates via the `Spreadsheet` interface. This interface is implemented by the `SpreadsheetImpl` class.

There are three additional classes within the `common` package:

  * `DummySpreadsheetImpl`,
  * `SpreadsheetImplException`, and
  * `XPathVariableResolverImpl`.

`DummySpreadsheetImpl` is a placeholder implementation of the `Spreadsheet` interface that was used for the development of the `cli` and `gui` packages when  the `SpreadsheetImpl` class has not yet been implemented. `SpreadsheetImplException` is an umbrella class for exceptions thrown during the construction of a `SpreadsheetImpl` instance . `XPathVariableResolverImpl` is a helper class that provides mapping from XPath variables to Java variables for the XPath processor.

There are also two additional XML files within the `common` package:

  * `transform.xsl` and
  * `transformed.xsd`.

When the `SpreadsheetImpl` class loads an ODS file, it checks its well-formedness and transforms it using the `transform.xsl` XSLT transformation to a simplified XML format. The output is validated against the `transformed.xsd` XML schema that describes the intermediary format and stored in-memory as a byte array. Any further queries are translated to XPath expressions and performed on the in-memory simplified representation.

# The `cli` package
The `cli` package implements the command-line interface of the program. Its `cli.Main` class receives arguments from the command-line, runs the corresponding queries on the input spreadsheets, and returns the result to the standard output in a text format.

The package is implemented using Apache Commons CLI library to parse command-line arguments and generate basic usage and help information. GNU-like option syntax is used:

    usage: java -jar pb138-ods-search.jar [-h] [-i] [-x] -s <arg> [FILE]...
       -h,--help             Help
       -I,--ignore-case      Use case-insensitive search
       -s,--string <arg>     String to be used for search
       -x,--exact-match      Use exact match search

There are also three resource bundle files inside the `gui` package:

  * `MainFrame.properties`,
  * `MainFrame_cs.properties`, and
  * `MainFrame_sk.properties`.

These files provide the English, Czech, and Slovak translation of the CLI.

# The `gui` package
The `gui` package implements the graphical user interface of the program, which is implemented via the Swing library. The user can load one or more spreadsheets and then execute queries on these. The results are displayed in a table as a list and can be sorted based on different criteria. When a result is selected, a second table displays the cell and its surroundings in the original spreadsheet to provide contextual information.

There are five classes inside the `gui` package:

  * `MainFrame`,
  * `ResultTableModel`,
  * `ContextTableModel`,
  * `ColumnNumber`, and
  * `ColumnNumberCellRenderer`.

The `MainFrame` class implements the main frame of the GUI. The `ResultTableModel` and `ContextTableModel` implement the data models of the table of results and the table with contextual information about the selected cell. The `ColumnNumber` class represents the column number in a spreadsheet and provides the `ColumnNumber:toString` method, which formats the colum number in base 26, as spreadsheet editors do. The `ColumnNumberCellRenderer` class is a cell renderer that changes the rendering of the cell number cells inside the table of results to the one provided by the `ColumnNumber:toString` method.

 ![The Swing GUI](gui.png)

There are also six resource bundle files inside the `gui` package:

  * `MainFrame.properties`,
  * `MainFrame_cs.properties`,
  * `MainFrame_sk.properties`,
  * `ResultTableModel.properties`,
  * `ResultTableModel_cs.properties`, and
  * `ResultTableModel_sk.properties`.

These files provide the English, Czech, and Slovak translation of the GUI.
