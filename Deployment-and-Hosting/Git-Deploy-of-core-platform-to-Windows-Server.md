mkdir <repo>

cd <repo>

git init

git remote add -f origin 
https://eonicsource.visualstudio.com/ProteanCMS/_git/ProteanCMS

git config core.sparseCheckout true
git sparse-checkout set V6_wwwroot/ptn/ V6_wwwroot/bin/ wwwroot/ewcommon/



git sparse-checkout list

echo "V6_wwwroot/ptn/" >> .git/info/sparse-checkout

echo "wwwroot/ewcommon/" >> .git/info/sparse-checkout

echo "GACInstaller/bin/Release/" >> .git/info/sparse-checkout


git pull origin master

git fetch --all
git reset --hard origin/master
git pull origin master



mklink /d F:\HostingSpaces\ptn F:\HostingSpaces\ProteanCMS\V6_wwwroot\ptn

mklink /d F:\HostingSpaces\ewcommon_v5-1 F:\HostingSpaces\ProteanCMS\wwwroot\ewcommon


git remote add -f origin https://eonicsource.visualstudio.com/ProteanCMS/_git/ProteanCMS.wiki.git
