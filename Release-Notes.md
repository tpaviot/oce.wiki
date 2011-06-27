This page contains release notes for each version released. Please add notes of the current version on the top of the page.

### Version 0.4.0 (in development)

This release focused on improving code quality and the cmake build system.

- CPack support : including DEB,RPM and MacOsX package generation
- CTest support : initial infrastructure to develop unit tests using googletest and CTest. Actually working in Linux and MacOsX.  
- CDash support : go to http://my.cdash.org/index.php?project=OCE to see the status of the tests on various platforms 
- Fixed many compiler warnings: this allows to have a cleaner compilation and also helped in finding some bugs. Probably many of the annoying MSVC CRT debug error windows are also gone.  
Some warnings may still be present, and will be fixed in successive versions. 
- Added NMake support 
- Drastically reduced MSVC compilation time, using precompiled headers
- Added version information in Win32 DLLs: this information will be useful for installers and packaging systems.
- Let OCEConfig.cmake use relative paths in order to allow moving install tree (related to Linux and MacOsX)

***