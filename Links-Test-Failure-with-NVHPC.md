Links test failure occurs on Polaris when you build & test HDF5 with

* Mixing modules via Spack
* Using Autotools first and then use CMake
 
```
38: Testing H5Pset/get_elink_cb()                                        
38: -- Error Output :
38: free(): invalid pointer
38: 
38: CMake Error at /home/hyoklee/hdf5/config/cmake/runTest.cmake:130 (message):
38:   Failed: Test program /home/hyoklee/hdf5/build/bin/links exited != 0.
38: 
38: 
38: 
2/3 Test #38: H5TEST-links .....................***Failed    2.54 sec
```

Link test failure occurs on Perlmutter when you use login node and run `make -j test`.
