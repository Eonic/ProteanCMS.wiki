### GetPageContentFromSelect

This will be passed the where portion of a SQL statement and will add content to the page based on the where statement. This funciton contains all the logic to respect page permissions, statuses and wheather you are logged into the admin system. It also calls moDbHelper.AddDataSetToContent which formats the dataset result and adds as the correct XML to the site page.

No content really should be added to the page without calling .AddDataSetToContent otherwise the result will not be consistent.