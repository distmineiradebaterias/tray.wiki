##Apple##

 1. Install JDK 7 or higher via: http://www.oracle.com/technetwork/java/javase/downloads/
 
 1. Install homebrew via:
 ```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
 1. Install dependencies via:
 ```bash
brew install git ant
```


## Download source, compile ##

 1. Clone the repository:
 ```bash
git clone -b 1.9 https://github.com/qzind/qz-print
```

 1. Switch to the qz-print directory:
 ```bash
cd qz-print/qz-print
```

 1. Compile
 ```
ant
```

 2. Run
 ```
java -jar out/dist/socket/qz-tray.jar
```