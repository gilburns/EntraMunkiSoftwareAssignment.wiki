
###  Create a Preference File configuration profile for software title assignment  
Preference File settings can be managed in Intune using the **Templates** -> **Preference File** configuration.  

Click the **Create** -> **New Policy** button.  

* For Profile type, select **Templates**, then select **Preference File** from the list. Then click the **Create** button.  
* Name your profile using a preferred naming standard and then click **Next**.  
* Specify the **Preference domain name**, it is important to match the name you will look for in the Munki Condition. Letter case matters here. In the screenshot example below, the domain is ```com.companyname.software.snagit```    
	  
![Import Preference File](Images/New%20Software%20Title%20configuration.png "Import Preference File")    
  
* Select the XML preference file you want to use. In the case of the software Munki Condition, it only looks for the presence of the file, not the contents. So, while it can't be an empty file, the contents make no difference. I use the same contents for all my software titles as seen above  
* Click the **Next** button  
* Assign the profile to your appropriate device or user group.  In the case of some software titles, it may just be a static group that you assign individual users to.
    
      
### Working with Preference configuration in Intune  
The XML files are essentially just macOS plist files with the, opening and closing key tags removed.  

Opening keys:  
`<?xml version="1.0" encoding="UTF-8"?>`  
`<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">`  
`<plist version="1.0">`  
`<dict>`  

  
Closing keys:  
`</dict>`  
`</plist>`  
    
For all practical purposes, you can open a standard xml plist file and remove those sections and use it in Intune. I'm really not sure why Microsoft decided not to just support standard plist files. It really would have been easier for everyone. :-)

Important Note: If the plist file is in binary format, you need to convert it to xml format to use it with Intune.  
`plutil -convert xml1 /path/to/plist_file.plist`
  
Intune documentation on working with preference files:  
[https://learn.microsoft.com/en-us/mem/intune/configuration/preference-file-settings-macos](https://learn.microsoft.com/en-us/mem/intune/configuration/preference-file-settings-macos)
