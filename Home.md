# Classlib developers guide
<b><i>Important : This is a work in progress with informations gathered from many sources, like <a href="http://www.jnode.org/node/2973">http://www.jnode.org/node/2973</a></i></b>

The JNode class library (Classlib) can be seen as the "JDK for JNode". It's compound of classes from <a href="http://openjdk.java.net/">OpenJDK</a>, <a href="http://icedtea.classpath.org/wiki/Main_Page">IcedTea</a> and <a href="https://www.gnu.org/software/classpath/">GNU Classpath</a>. It also contains JNode specific classes and tools.

## Native binding
In JNode, each method marked _native_ must have its java implementation.

Let say we have the following class :

    package my.pkg;
    public class MyClass {
        private int aPrivateValue;

        private native int aNativeMethod(char c);

        private static native String aStaticNativeMethod(char c);
    }

The Classlib developer must add the following class : 

    package my.pkg;
    public class NativeMyClass {
        private static int aNativeMethod(MyClass myClass, char c) {
            // implementation of the native method for JNode
            return myClass.aPrivateValue;
        }

        private static String aStaticNativeMethod(char c) {
            // implementation of the native method for JNode
            return c + " ";
        }
    }

The key points are :
* Create a class in the same package.
* Prepend _Native_ to the class name (even if it already starts with _Native_) to get the new class name.
* In the new class, copy each method marked as _native_ and modify the signature : 
  * Remove the _native_ keyword
  * If the method is not _static_, add the _static_ keyword and add an extra argument at the first place : the type of this argument must be the source class
  * If the method is _static_, there is no more modification to do

The above work is (almost) completely done by _NativeStubGenerator_ class.


