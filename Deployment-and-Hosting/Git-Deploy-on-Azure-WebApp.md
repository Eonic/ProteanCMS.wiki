We recommend setting up a Filestore on Azure Storage and mounting it to the webapp. this allows you to have multiple deployment slots or app sharing the same files.

Create a Storage Account
Create a FileShare call it ProteanCMS

in the webapp go to

Settings > Configuration > Path Mappings

Scroll down to add storage mount

pick the account and fileshare and call it proteancms


[Authenticate with your Git repos - Azure Repos | Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/repos/git/auth-overview?view=azure-devops&tabs=Windows)

Create a folder for ProteanCMS and mount it so you have 

/mounts/ProteanCMS

You need to use azure portal to open a powershell window to the web app then in Advacned Tools > Go
go to Debug Console > Powershell

Get a PAT from your Azure Repo.
``
run the following script




```
cd..
cd mounts/proteancms

mkdir production

cd production

git init

git config core.sparseCheckout true
echo "V6_wwwroot/ptn/" >> .git/info/sparse-checkout 
echo "V6_wwwroot/bin/" >> .git/info/sparse-checkout 
echo "wwwroot/ewcommon/" >> .git/info/sparse-checkout 


$MyPat = '#########'

# Build Authorization header
$headerValue = "Authorization: Basic " + [Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes(":" + $MyPat))

# Configure Git to use this header
git config --global http.extraheader "$headerValue"
git remote add -f origin https://eonicsource.visualstudio.com/ProteanCMS/_git/ProteanCMS
git pull origin master
```
