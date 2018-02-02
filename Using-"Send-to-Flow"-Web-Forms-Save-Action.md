First create the web form (or use a sample one) and add a "Send to Microsoft Flow" action to it. Copy the "Request Body JSON Schema" field value to the clipboard.

![form actions](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/form%20actions.png)

![form actions](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/wffm_dialog.png)

Then [create](https://emea.flow.microsoft.com/en-us/) a blank Microsoft Flow and choose a trigger called "When a HTTP request is received" to it. Paste the text from clipboard to the "Request Body JSON Schema" field

![flow trigger](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/flow%20trigger%20empty.png)

Now add any action (required to get the post URL), save the Flow and copy the "HTTP POST URL" to Sitecore field.

![flow trigger complete](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/flow%20trigger%20complete.png)

That's it! Now all Web Form submits will be posted to Microsoft Flow. With a few clicks you can build the flow for your form.

![dynamics](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/crm%20connector.png)   ![form fields](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/form_fields.png)

Here is the sample with Dynamics, Slack, and custom condition in on Flow:

![flow](https://github.com/adoprog/Sitecore-Flow/raw/master/wiki/images/sitecoreflow.png)
