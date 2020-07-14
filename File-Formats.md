### Version 3.5.0 
In version 3.5.0 the XML files was renamed from XML to tapn, it however still uses the 2.0 file format.

### Version 2.0 Format
With the release of TAPAAL version 2.0 and introduction of templates the XML format also changed.
  * TapnXmlLoader: The current 2.0 format
  * TapnLagacyXmlLoader: Parses the old 1.0 format (tested back to version 1.1)

When loading a net TAPAAL will first try to load it using the current format, if that fails it fallbacks to TapnLagacyXmlLoader.

### Version 1 Format

The version 1 format was a naive extension of the original PIPE xml/PNML format.