### Entra ID Munki Software Assignment Overview  
    
This is really a pretty straight forward process. At a high level it looks like this:  
- In Intune, you create a MDM delivered configuration profile and scope it to a static or dynamic group
- Intune MDM delivers preference files to **/Library/Managed Preferences**  
- Munki looks for the presence of those files or the contents of the files with a [Munki Condition](https://github.com/munki/munki/wiki/Conditional-Items)  
- If a specific file is there, or it has a specific preference key, then a software title becomes available for installation  
    

**That's really all there is to it.**  
    

There are Munki Conditions for the following items managed by membership of Entra ID groups:
- Software Title Assignment  
- User Country Location  
- User Job Title  
- User Office Location  
    

See the [[Getting Started]] page for more specifics about how to implement.  

