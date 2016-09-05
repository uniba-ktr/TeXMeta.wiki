For updating the repositories run the following script 

```[bash]
#!/bin/bash
REPOS="SemiTeX PresTeX ProjTeX ThesTeX PostTeX"

for repo in $REPOS
do
	cd $repo && make init
	git add .
	git commit -am "Updated to latest meta repo"
	git push
	cd ..
done
```