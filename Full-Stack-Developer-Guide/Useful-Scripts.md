To delete all of one kind of content


```
delete from tblAudit where nAuditKey in (Select nAuditId from tblContent where cContentSchemaName = 'Job')

delete from tblContent where cContentSchemaName = 'Job'
```
