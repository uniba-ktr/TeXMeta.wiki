# TeXMeta wiki

## Defined Commands

## Testing

For testing the ability to build all dependent projects run the following script:

```[bash]
#!/bin/bash

sudo rm -rf TestTex
mkdir TestTex
cd TestTex

git clone git@github.com:uniba-ktr/SemiTeX.git
git clone git@github.com:uniba-ktr/PresTeX.git
git clone git@github.com:uniba-ktr/ProjTeX.git
git clone git@github.com:uniba-ktr/ThesTeX.git

sed -i "s/base\ =\ \./base\ =\ \.\./g" SemiTeX/Makefile
sed -i "s/base\ =\ \./base\ =\ \.\./g" PresTeX/Makefile
sed -i "s/base\ =\ \./base\ =\ \.\./g" ProjTeX/Makefile
sed -i "s/base\ =\ \./base\ =\ \.\./g" ThesTeX/Makefile

cd SemiTeX
make prepare
make all

cd ..
cd PresTeX
make prepare
make all

cd ..
cd ProjTeX
make prepare
make all

cd ..
cd ThesTeX
make prepare
make all
```


