# Installation

After installing the Sitecore module, you also need to install the xConnect part:

1) Copy the Sitecore.Flow.dll into the "%xconnect%\App_data\jobs\continuous\AutomationEngine" folder 
2) Copy "sc.MarketingAutomation.ActivityTypes.xml" into the "%xconnect%\App_data\jobs\continuous\AutomationEngine\App_Data\Config\sitecore\MarketingAutomation_Custom" (create the folder if not exists)
3) Restart the Marketing Automation service for the changes to take effect.

Note, that starting from version 1.1.4 the integration supports Sitecore 9.0.1 and up, as the Marketing Automation core was upgraded to use Angular 5 in this release.

![Marketing Automation](https://github.com/adoprog/Sitecore-Flow/blob/master/wiki/images/Automation/ma_flow.png)