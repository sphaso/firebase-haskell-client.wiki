### deprecated with the new LTS: dev: instructions for installing the 7.2 version of jwt

1. >cabal install jwt
2. find the cabal packages directory on your system (on linux: hidden folder .cabal in home, on windows: `userdir`\AppData\cabal)
3. locate the tarball in the packages directory
4. untar the tarball to a destination of your choice
5. In stack.yaml, Place this destination path in a new line under the - '.' (no quotes necessary, just a - at the beginning of the line).
6. remove (but remember/backup) all jwt references from the .cabal file
7. >stack build
8. recreate the jwt refs in the .cabal file
9. >stack build