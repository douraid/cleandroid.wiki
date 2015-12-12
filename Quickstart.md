# **Cleandroid quickstart**

### **Installing Cleandroid**

To install Cleandroid to your project, there are 2 methods:

**1: Download and import it as an android library:** 

Refer to the [project home](https://github.com/douraid/cleandroid), and then click on the Download ZIP button. Once you've downloaded the archive, extract it and import it in your project using your preferred IDE. There are versions of the library, one built for Eclipse ADT plugin, and the another gradle-based for Android Studio.

**2: Compile the dependency with gradle:** 
If you prefer using gradle dependencies, add the JitPack to the repositories section in your build.gradle file as shown in the following :

    allprojects {

        repositories {
            ...
            maven { url "https://jitpack.io" }
        }
    }

Next, add the dependency:

    dependencies {
		compile 'com.github.User:Repo:Tag'
	}
