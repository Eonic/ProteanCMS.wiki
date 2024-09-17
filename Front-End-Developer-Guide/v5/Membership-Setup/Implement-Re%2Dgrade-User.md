To provide a workflow to easily change the membership level of a user.

1. First create the buttons in the admin system group list page. Copy into the theme admin.xsl the following:

```
<xsl:template match="user[parent::directory/@parName='Trade Applications']" mode="bespokeUserButtons">
    <br/>
    <a class="btn btn-xs btn-success" href="?ewCmd=RegradeUser&amp;parId={@parId}&amp;id={@id}&amp;existingGroupId={ancestor::directory/@parId}&amp;newGroupId=2505,1293&amp;messageId=approve"><i class="fas fa-check">&#160;</i>&#160;Approve</a>
    <a class="btn btn-xs btn-warning" href="?ewCmd=RegradeUser&amp;parId={@parId}&amp;id={@id}&amp;existingGroupId={ancestor::directory/@parId}&amp;newGroupId=3153&amp;messageId=decline"><i class="fas fa-times">&#160;</i>&#160;Decline</a>
  </xsl:template>
```
 Where "Trade Applications" is the name of the group you want to move members from and newGroupId is the id or the ids comma separated of the groups you want  to move the users too.

2. Now we copy in the regradeUser.xml xform from common/xforms/directory to the local folder and make the appropriate changes to show the user details required here. This is where you can also add the default messages to be sent. Where the id of the message is passed from the buttons above.

3. Finally We copy in the RegradeAlert.xsl from common/xsl/email to a local folder and modify the style of this email appropriately.

---

- [Back to Membership Setup](/Front-End-Developer-Guide/v5/Membership-Setup)

---


