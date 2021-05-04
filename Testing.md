## Overview

The tests for the CAM-KP-API project have been split in to 2 groups: Unit & Integration.  The Unit tests can be found in https://github.com/NCATS-Tangerine/cam-kp-api/tree/master/src/test/scala & the Integration tests can be found in https://github.com/NCATS-Tangerine/cam-kp-api/tree/master/src/it/scala.   

### Running Unit tests

SBT (Scala Build Tool) is the library used to manage development specific tasks in a CAM-KP-API project.  The following are a few useful commands to run one or more of the Unit tests:

```
$ sbt test
$ sbt testOnly org.renci.cam.test.QueryServiceTest
```

### Running Integration tests

Note that the Integration tests depend on a locally deployed Docker container image of the CAM-KP-API project.  As such, commands to build and deploy an image to a local Docker container are included.

```
$ sbt docker:stage docker:publishLocal
$ sbt it:test
$ sbt it:testOnly org.renci.cam.it.QueryServiceTest
```


