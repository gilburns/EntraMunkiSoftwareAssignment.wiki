
### Customize the condition script(s) for your company:      
Once you download the Munki Condition scripts here, you will want to customize them for your company and environment.  
1. The script presented here all use **com.companyname.xxxxxxxx**
2. You can technically leave it as is, but likely you will want to edit them to match your company domain. (Optional)
3. What ever you do, the domain you use in the script, should **exactly** match the domain in the [configuration  profiles](Create%20a%20Preference%20File%20configuration%20profile%20for%20a%20software%20title%20based%20scope) you deploy.  
4. Only change the `com.companyname` part of the script. Leave the part after as is.  
5. Case matters for the domain. Match it exactly to the configuration profiles.  
  
  
**Script Example:**  
![Domain Name in scripts](Images/Domain%20Name%20Check.png)
  
            
### Creating an Apple Installer package for deploying Munki conditional scripts:  
  
This project is a few years old, but it still works great to create a pkg to distribute your condition scripts for Munki to use.  
   - [https://github.com/gerritdewitt/Munki-Conditions](https://github.com/gerritdewitt/Munki-Conditions)  
    

