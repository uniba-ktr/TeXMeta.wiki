For testing the ability to build all dependent projects run the following script:

```[bash]
#!/bin/bash

sudo rm -rf TestTex
mkdir TestTex
cd TestTex

git clone --depth 1 git@github.com:uniba-ktr/SemiTeX.git
git clone --depth 1 git@github.com:uniba-ktr/PresTeX.git
git clone --depth 1 git@github.com:uniba-ktr/ProjTeX.git
git clone --depth 1 git@github.com:uniba-ktr/ThesTeX.git
git clone --depth 1 git@github.com:uniba-ktr/PostTeX.git

sed -i "s/base\ :=\ \./base\ :=\ \.\./g" SemiTeX/Makefile
sed -i "s/base\ :=\ \./base\ :=\ \.\./g" PresTeX/Makefile
sed -i "s/base\ :=\ \./base\ :=\ \.\./g" ProjTeX/Makefile
sed -i "s/base\ :=\ \./base\ :=\ \.\./g" ThesTeX/Makefile
sed -i "s/base\ :=\ \./base\ :=\ \.\./g" PostTeX/Makefile

cd SemiTeX
make

cd ../PresTeX
make

cd ../ProjTeX
make

cd ../ThesTeX
make

cd ../PostTeX
make
```