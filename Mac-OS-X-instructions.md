This is for Mac OS X Mavericks (10.9)

**Install dependencies**

Install brew (package manager for OS X, http://brew.sh) using:

```
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

Then install boost and glew using brew:
```
brew install boost
brew install glew
```

Download and run the Qt 4 Mac installer from http://qt-project.org/downloads#qt-lib

Install cmake and Xcode (also run Xcode once to set it up)

**Compile**

Open CMake