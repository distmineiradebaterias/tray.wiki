See also [README.md](../blob/1.9/README.md)

##Install Dependencies##

####OS X####

 1. Install JDK 7 or higher via: http://www.oracle.com/technetwork/java/javase/downloads/
 
 1. Install homebrew via:

 ```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
 1. Install dependencies via:

 ```bash
brew install git ant
```

####Ubuntu####

 1. Install dependencies via:

 ```bash
sudo apt-get install git openjdk-7-jdk ant nsis makeself
```

---

## Download source, compile ##

 1. Clone the repository:

 ```bash
git clone https://github.com/qzind/qz-print
```

 1. Switch to the qz-print directory:

 ```bash
cd qz-print/qz-print
```

 1. Compile:

 ```
ant
```

 1. Run

 ```
java -jar out/dist/socket/qz-tray.jar
```

---

## Package ##

#### Windows ####

 * Package using NSIS:

 ```cmd
ant nsis
```

#### Apple ####
 * Package using pkgbuild

 ```bash
ant pkgbuild
```

#### Linux ####
 * Package using makeself

 ```bash
ant makeself
```
 