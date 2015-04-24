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

* IDataImporter

* IExtractConfiguration

* IValueAssigner

* IParser

* IDataSourceLocation

* ICriteria