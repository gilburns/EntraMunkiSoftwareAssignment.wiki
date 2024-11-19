
###  Create a Preference File configuration profile for dynamic groups  

So, you want to use department, country, or office location in a Munki Condition?  
  
Unfortunately, Intune supports a very limited set of token substitutions in configuration profiles. To achieve this, you will potentially need multiple profiles with hardcoded values and then use a [dynamic group](Create%20a%20dymanic%20Entra%20ID%20Group.md) to scope the profiles to machines.  

The good news is that you don't necessarily need to create a profile for EVERY possible department or location in your organization. You only need to create the ones you intend to use in your Munki Conditions for scoping the software. Obviously if you run into a situation down the road where you need to scope a department that doesn't have the matching configuration profile, you will need to create more.  

**Intune supports the following token types in the configuration profile:**  
| Token Value in profile | Example Resulting Data |
| --- | --- |
| {{userprincipalname}} | John@contoso.com |
| {{mail}} | John@contoso.com  |
| {{partialupn}} | John |
| {{accountid}} | fc0dc142-71d8-4b12-bbea-bae2a8514c81 |
| {{deviceid}} | b9841cd9-9843-405f-be28-b2265c59ef97 |
| {{userid}} | 3ec2c00f-b125-4519-acf0-302ac3761822 |
| {{username}} | John Doe |
| {{serialnumber}} | F4KN99ZUG5V2 |
| {{serialnumberlast4digits}} | G5V2 |
| {{aaddeviceid}} | ab0dc123-45d6-7e89-aabb-cde0a1234b56 |
| {{issupervised}} | True |
| {{OnPremisesSamAccountName}} | contoso\John |


Preference File settings can be managed in Intune using the **Templates** -> **Preference File** configuration.  
  
Click the **Create** -> **New Policy** button.  

* For Profile type, select **Templates**, then select **Preference File** from the list. Then click the **Create** button.  
* Name your profile using a preferred naming standard and then click **Next**.  
* Specify the **Preference domain name**, it is important to match the name you will look for in the Munki Condition. Letter case matters here. In the screenshot example below, the domain is ```com.companyname.software.snagit```    
	  
![Import Preference File](Images/New%20User%20Department%20configuration.png "Import Preference File")    
  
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

