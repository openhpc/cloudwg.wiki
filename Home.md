Welcome to the cloudwg wiki!


[[Docs]] -- info on how to build Jekyll docs locally for tutorial dev work

[[SC20-TestCluster]] -- info on how the SC20 test cluster was set up

### Testing EventEngine

* Go to slack and get an EventEngine hash from Chris D.
* Go to [EventEngine](https://dashboard.eventengine.run/login) and enter the hash
* Go to https://openhpc.github.io/cloudwg/tutorials/pearc20/getting-started.html and set up packer and key pair named pearc20.pem
* Download tarball and try to do Exercise 1 and 3

~~~

$ wget -c https://github.com/utdsimmons/pearc2020/raw/master/ohpc-pearc20-tutorial.tar.bz2 -O - | tar -xj

~~~