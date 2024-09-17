To delete all of one kind of content


```
delete from tblAudit where nAuditKey in (Select nAuditId from tblContent where cContentSchemaName = 'Job')

delete from tblContent where cContentSchemaName = 'Job'
```



to rename countries for existing contacts

```
Update tblCartContact
set cContactCountry = 'England' 
where cContactCountry = 'uk' 
and  nContactDirId <> 0 
and  nContactCartId = 0 
```

---

- [Back to Full Stack Developer Guide](/Full-Stack-Developer-Guide)

---