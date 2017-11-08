This is the full API reference which includes parameters as well as the routes themselves.


### Hierarchal Structure

We need to consider that every airline in the system is it's own separate section of the system. This means that anything that pertains to that airline, be it schedule, fleet, etc. should only be accessed by that section of API.

The structure is as follows:

```
Root
|- Airlines
   |- Fleet
   |- TypeRatings
   |- Users
   |- Schedule
|- Users
   |- Logbook

```