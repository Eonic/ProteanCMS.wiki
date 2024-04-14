Steps to clean large files from Repository

1) Download bfg.jar file
2) Move it to the folder where you want to execute the bfg file
3) Open command prompt and go to that folder
4) Call batchfile 'LargeFileRemovalFromGitHub' with parameter repository path and git name
  eg LargeFileRemovalFromGitHub git://example.com/some-big-repo.git some-big-repo.git

5) Once executed batch file it wil upfate git hub with reduced blob/large files from the github
Note: makesure bfg jar file and batch file should be at same level in folder structure.

refercne for bfg
https://rtyley.github.io/bfg-repo-cleaner/
