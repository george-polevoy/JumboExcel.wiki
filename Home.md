Welcome to the JumboExcel wiki!

This documentation is for those who want to use the JumboExcel library, contribute code or documentation.

## Release roadmap
-v1.01 is available. It's production tested with .xsls documents compatible with Microsoft Excel 2010.
-v1.02 is planning to be released in April 2016. It will have few breaking changes in the API. In v1.02 we are going to tighten up API contracts, so probably some optional parameters to constructors will require explicit default values from the client.

## API design principles
Jumbo Excel library is designed to the twofold performance principle:
Do the big thing with a single stomp.

This apparent simplicity is achieved with internal sophistication. You will be surprised to few hundred thousands of cells written to disk in subsecond or a 20 million cells document written without an out of memory exception.

## Contributing guidelines
...