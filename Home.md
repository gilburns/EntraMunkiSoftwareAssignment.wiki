### Entra Munki Software Assignment wiki!  
    
This is really a pretty straight forward process. At a high level it looks like this:  
- Intune MDM delivers a preference file to **/Library/Managed Preferences**  
- Munki looks for the presence of that file with a [Munki Condition](https://github.com/munki/munki/wiki/Conditional-Items)  
- If the file is there, then a software title becomes available  
    
