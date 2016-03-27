It is possible to checkout the repository with both SVN or Git. Depending on which versioning tool you use, it might be necessary to import the Eclipse project, for instance if you use the command line version of git/svn client. Once get the local working copy of the repository it is necessary configure Eclipse properly.

Open the project properties and go to the section Java Build Path, it must be configured as follows.

The first thing to do is to set the folders _src/main/java_ and _src/test/java_ as source folders, so in the tab _Source_ click on _Add folder_ and then select both in the appeared dialog.

![Java build path - Source folder configuration](https://pasdam.github.io/batchRegexRenamer/wiki/images/buildPath_src.png)


Moreover, since BatchRegexRenamer depends on [pLib](https://github.com/pasdam/pLib), this latter must be specified as required project (so it has to be already in the workspace).

![Java Build Path - Required projects configuration](https://pasdam.github.io/batchRegexRenamer/wiki/images/buildPath_projects.png)


And finally, to perform the unit test, JUnit has to be imported as library.

![Java Build Path - Required projects configuration](https://pasdam.github.io/batchRegexRenamer/wiki/images/buildPath_libs.png)