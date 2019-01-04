### Compatibility

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### JDK
 * QZ Tray 2.0
  * :warning: JDK8 + [JavaFX](https://docs.oracle.com/javafx/) is required for high-resolution (>72 dpi) HTML printing.
  * :warning: By default, JavaFX is **NOT** included in OpenJDK
    * :bulb: Older Ubuntu versions can get Oracle JDK8 + JavaFX here: http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

 * QZ Tray 1.9
  * JDK7 is sufficient for building QZ Tray/QZ Print 1.9

### Contents

 * [Windows](#windows)
 * [Mac](#mac)
 * [Ubuntu](#ubuntu)
 * [Fedora](#fedora)
 * [Cloning Source Code](#clone-source-code)
 * [Compiling](Compiling)

### Windows
1. Install [:warning:](#jdk)**JDK 7** or higher:

   http://www.oracle.com/technetwork/java/javase/downloads/
1. Download and extract **Apache Ant**:

   https://ant.apache.org/bindownload.cgi
1. Setup **environment variables** `JAVA_HOME`, `PATH`, etc:
   * Assume Ant is installed in `c:\ant\`. The following commands set up the environment:
     ```
      set ANT_HOME=c:\ant
      set JAVA_HOME=c:\jdk1.7.0_51
      set PATH=%PATH%;%ANT_HOME%\bin
     ```
   http://ant.apache.org/manual/install.html#setup
1. Install **NSIS 3.0+**:

   http://nsis.sourceforge.net/Download
1. Install **git**:

   https://git-scm.com/download/win

### Mac
 
1. Install command line tools for OS X (installation methods vary)

1. Install [:warning:](#jdk)**JDK 7** or higher via: http://www.oracle.com/technetwork/java/javase/downloads/

1. Install **homebrew** via:

   ```bash
   ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```
1. Install **brew dependencies** via:

   ```bash
   brew install ant makeself nsis
   ```

1. Install **git**:

   https://git-scm.com/download/mac

### Ubuntu

1. Install **all dependencies** ([:warning:](#jdk)jdk7, ant, nsis, makeself) via:

   ```bash
   sudo apt-get install git openjdk-7-jdk ant nsis makeself
   ```
 
### Fedora
1. Install **all dependencies** ([:warning:](#jdk)jdk, ant, nsis, makeself) via:

   ```
   sudo yum install git java-1.?.0-openjdk-devel java-1.?.0-openjdk-openjfx-devel ant nsis makeself
   ```

---

### Clone Source Code

1. Clone the repository:

* QZ Tray
   ```bash
   git clone https://github.com/qzind/tray
   ```

    > **Note:** This will clone the source code for the default branch of the software.  To clone a non-default branch, you would need to specify that branch name i.e. `-b foo`

---

### Compile

1.  See separate [compiling](Compiling) tutorial.