
# Dynamics CRM Comments & Rich Text Editor
In Salesforce Comment (which is specific to Case entity) that lets you add, edit and delete public and private comments on a case. Comments can remain private or be made publicly available to a case's contact on the customer portal.

Dynamics CRM doesn’t provide anything like comments in Salesforce. We can use the OOB notes and attachments but notes have some limitations for example it doesn’t provide a rich text editor. Also, Dynamics CRM doesn’t provide OOB rich text editor or any control that support rich text. There are some scenarios where rich text will be ideal to use in Dynamics. Our solution takes the idea of Salesforce comments and makes it scalable to associate it to any entity in Dynamics CRM as per your needs. And it also provides a rich text control you can easily use on entity form. 

<a href="https://insightdynamics.wordpress.com/crmcomment/"><img src="https://insightdynamics.files.wordpress.com/2017/06/crmcomment.png" alt="" width="611" height="295" class="aligncenter size-full wp-image-112" /></a>

<h2>How to use Comments:</h2>

<ol>
<li>Import the solution to your organization.</li>
<li>If you are associating comments with entity other than Case then:
<ul>
<li>Create 1-N relationship for entity you are associating the Comments with.</li>
<li>Add new option value to "Regarding Object Type" global OptionSet. Set the option label as entity display name and value as entity object type code.</li>
</ul>
</li>
<li>If you want to add any other comment types (other than Public &amp; Private) you can add new types to "Comment Type" global OptionSet.</li>
<li>To restrict the comment types (ex: Private) to specific security roles configure the allowed security roles in "Comment Configuration Item" entity.</li>
<li>Add the HTML Web Resource "CommentListView.html" on to the Form. Pass record object-type code and unique identifier as parameters. Also pass regarding attribute schema name as custom parameter.</li>
<li><a href="https://insightdynamics.wordpress.com/commentlistviewconfiguration/"><img src="https://insightdynamics.files.wordpress.com/2017/06/commentlistviewconfiguration.png" alt="" width="593" height="662" class="aligncenter size-full wp-image-107" /></a></li>
<li>Publish the changes.</li>
</ol>


<h2>How to use Rich Text Editor:</h2>

<a href="https://insightdynamics.wordpress.com/richtexteditor/"><img src="https://insightdynamics.files.wordpress.com/2017/06/richtexteditor.png" alt="" width="611" height="280" class="aligncenter size-full wp-image-111" /></a>


<ol>
<li>Import the solution to your organization.</li>
<li>Create two custom multiline text fields with maximum size to store HTML and plain text content.</li>
<li><a href="https://insightdynamics.wordpress.com/commenthtmltextfield/"><img src="https://insightdynamics.files.wordpress.com/2017/06/commenthtmltextfield.png" alt="" width="611" height="351" class="aligncenter size-full wp-image-108" /></a></li>
<li><a href="https://insightdynamics.wordpress.com/commentplaintextfield/"><img src="https://insightdynamics.files.wordpress.com/2017/06/commentplaintextfield.png" alt="" width="611" height="361" class="aligncenter size-full wp-image-109" /></a></li>
<li>Include the fields on the form and set visibility to false.</li>
<li>Insert the Webresource "CommentFormEditor.html" on to form and pass field schema names that created above to respective custom parameters (htmlcommentfield &amp; plaintextcommentfield)</li>
<li><a href="https://insightdynamics.wordpress.com/richtexteditorconfiguration/"><img src="https://insightdynamics.files.wordpress.com/2017/06/richtexteditorconfiguration.png" alt="" width="594" height="664" class="aligncenter size-full wp-image-110" /></a></li>
<li>Publish the changes.</li>
</ol>
