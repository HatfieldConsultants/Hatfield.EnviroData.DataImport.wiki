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

 * Contains properties, a property parser and a value assigner to map it back to the domain

* IValueAssigner

* IParser

* IDataSourceLocation

* ICriteria