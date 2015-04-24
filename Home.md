Welcome to the Hatfield.DataImport wiki!

## Requirement
* Standalone system
* Multiple input sources
* Data Storage independent
* Domain independent
* Expandable to multiple domains
* Scalable to handle higher volumes of incoming data
* Configurable


***
## Design


### Detail of interfaces

* IDataToImport

 * Contains all incoming data as a single object (for example, in the case of a CSV file a `string [][]` )

* IDataSource

 * This interface represents the type of data coming in (CSV, API, FTP, etc.)

* IImporterFactory
 
 * Used to build an implementation of an importer

* IDataImporter

 * Main 'working' interface that contains the extractor as well as implementation-specific `ICriteria` and `IConfiguration`

* IExtractConfiguration

 * Contains properties, a property parser and a value assigner (see below)

* IValueAssigner
 
 * Set up to assign extracted values back to the domain

* IParser

 * For parsing the received data object, at a specified location within the object

* IDataSourceLocation

 * Helps specify where exactly the data should be extracted from; for example, CSV implementation might specify row 5, column 4

* ICriteria

 * Rules that need to be met by the extracted object