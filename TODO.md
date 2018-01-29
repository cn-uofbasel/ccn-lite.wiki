This Page describes the upcomming development and things TODO.

# TODO

* Automatic Build and functionality testing must be "recreated" (sth like Travis)

  * Build test, call cmake.

  * Simple packet transmission and forwarding test over two nodes

  * Simple NFN test?

* For IoT Scenarios, use of malloc should be reduced.

  * Replace with static memory, allocated outside (before function call) and hand over pointers.

* Code for MGMT must be updated

  * Either remove NDNTLV code or change entire MGMT to NDNTLV

* Check for corner cases:

  * Test with broken packets (maybe Fuzzing)

  * Search for possible bufferoverruns

* Remove all remaining global variables
