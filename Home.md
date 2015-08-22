# Classlib developers guide

<b><i>Important : This is a work in progress with informations gathered from many sources, like <a href="http://www.jnode.org/node/2973">http://www.jnode.org/node/2973</a></i></b>

The JNode class library (Classlib) can be seen as the "JDK for JNode". It's compound of classes from <a href="http://openjdk.java.net/">OpenJDK</a>, <a href="http://icedtea.classpath.org/wiki/Main_Page">IcedTea</a> and <a href="https://www.gnu.org/software/classpath/">GNU Classpath</a>.

The main source tree of JNode is in the trunk svn directory while the OpenJDK 6 based JNode class library resides in the classlib6 directory (which is a sibling of trunk).
If someone intends to work on the class library it is recommanded to check out classlib6 in a separate directory.

Under the current circumstances from the classlib6 subproject we produced two files: classlib.pack.gz and classlib-src.jar.bz2. These are added to the all/lib directory of trunk. After an SVN update the build process will pick them up and convertem them into a format suitable for consuption by the main JNode project (classlib.jar and classlib-src.jar are created in the same directory).

Certain aspects of the classlib6 build proccess are not yet fully worked out. Also on in the main JNode project certain build optimizations are being considered.
