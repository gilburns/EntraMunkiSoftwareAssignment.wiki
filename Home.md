### Entra Munki Software Assignment wiki!  
    
This is really a pretty straight forward process. At a high level it looks like this:  
- Intune MDM delivers a preference file to **/Library/Managed Preferences**  
- Munki looks for the presence of that file or the contents of the file with a [Munki Condition](https://github.com/munki/munki/wiki/Conditional-Items)  
- If the file is there, or it has the preference key you are looking for, then a software title becomes available  
    
    
That's really all there is to it.  

There are Munki Conditions for the following items:
- Software Title Assignment  
- User Country Location  
- User Job Title  
- User Office Location  



