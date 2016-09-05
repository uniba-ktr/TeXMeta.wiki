For testing the ability to build all dependent projects run the following script:

```[bash]
#!/bin/bash
REPOS="SemiTeX PresTeX ProjTeX ThesTeX PostTeX"

sudo rm -rf TestTex
mkdir TestTex
cd TestTex

for repo in $REPOS
do
	git clone --depth 1 git@github.com:uniba-ktr/$repo.git
	sed -i "s/base\ :=\ \./base\ :=\ \.\./g" $repo/Makefile
	cd $repo && make && cd ..
done
```