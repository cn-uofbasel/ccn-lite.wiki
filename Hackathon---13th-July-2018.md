## Agenda
* Unit tests in CCN-lite
* Data structures

## Participants
* Cenk Gündogan (HAW)
* Michael Frey (MSA Safety)

## Topics
### Unit tests in CCN-lite
The goal is to have [CMocka](https://cmocka.org/) ready for CCN-lite. Tests (and mocks) should be in a directory test/ in the project root and integrated in the CMake-based build process. I've started a branch (latest changes need to be committed) over [here](https://github.com/mfrey/ccn-lite/tree/testing).

### Data structures
We want to start to refactor the interface for accessing various data structures across CCN-lite. One good starting point might be the content store. There is already a [ticket](https://github.com/cn-uofbasel/ccn-lite/issues/281) which discusses some ideas, such as callbacks and a unified interface for accessing the content store (and hence allow to provide different implementations).

#### Ideas
##### NDN-CPP
I've thought it might be a good idea to look how NDN does it. The [Data API](http://named-data.net/doc/ndn-ccl-api/data.html) is a good starting point.