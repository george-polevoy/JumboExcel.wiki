Welcome to the JumboExcel wiki!

## NuGet
Please check out the [NuGet packages](https://www.nuget.org/packages/JumboExcel/).

## Build status
### Development branch
Travis
[![Build Status](https://travis-ci.org/george-polevoy/JumboExcel.svg?branch=develop)](https://travis-ci.org/george-polevoy/JumboExcel)

Appveyor
[![Build status](https://ci.appveyor.com/api/projects/status/660an5g49af350r6?svg=true)](https://ci.appveyor.com/project/george-polevoy/jumboexcel-s6b3d)

## Release roadmap
* v1.0.1 is available. It's production tested with .xsls documents compatible with Microsoft Excel 2010.
* v1.0.2 is planning to be released in April 2016. It will have few breaking changes in the API. In v1.0.2 we are going to tighten up API contracts, so probably some optional parameters to constructors will require explicit default values from the client.

## API design principles
Jumbo Excel library is designed to the twofold performance principle:
Do the big thing with a single stomp.

This apparent simplicity is achieved with internal sophistication. You will be surprised to few hundred thousands of cells written to disk in subsecond or a 20 million cells document written without the infamous out of memory exception.

One principle is immutability and transiency of elements. Nothing is hanging in caches upon operation. There are no static fields in library classes.

Another principle is guaranteed enumeration order. I will elaborate on this later, but the main principle is that the enumerations happen in document order and in order of appearance of the supplied arguments to the library functions and constructors of the elements used. This allows for design of a reliable streaming style document creation, for example when you are enumerating rows in a database.