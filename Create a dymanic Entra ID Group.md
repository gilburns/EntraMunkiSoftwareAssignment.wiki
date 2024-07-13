
To utilize the departments munki-condition, you will want to create Entra ID groups (If they don't already exist) for every department that you would like to target a software title to in Munki.

### New Dynamic Entra ID Group:  

Navigate to the *Groups* section in the Entra or Intune portal. Click the *New Group* button to start process of creating the new dynamic group(s).  
    
1. Enter a *Group Name*
2. Enter a *Group Description* (Optional)
3. Change the Membership type to *Dynamic User*
4. Click the *Add dynamic query* link to add the criteria  
<img src= "Images/New%20Departemnt%20Group.png" alt="New Departemnt Group" width="70%">  
    

For the query, enter values that will match what you are looking for. Here are a few example that would work for the Munki-Conditions:    

**Dynamic Query based on the Department of users:**  
```(user.department -eq "Marketing") and (user.accountEnabled - eq True)```  
(Substitute the department name you want to match)  
  
  
I like to include the account status in dynamic queries. That way, when people leave the organization and their account gets disabled, they will automatically fall out of the scope.  
  
If you have your query, you can click the *Edit* button on the top right of the **Rule syntax** field and paste it directly there. No need to enter the propertied line by line. You can click the *Validate Rules* tab if you want to check your work.  
  
<img src= "Images/New%20Departemnt%20Group%20Query.png" alt="New Departemnt Group" width="70%">    

Once satisfied with the rule, click the *Save* button to return to the previous rule creation screen. Then click the *Create* button for the new group to be active.  
    
As with all things Entra ID, it might take a minute or two to process the new dynamic group and populate the membership based on your rules.  
    
### New Preferences Configuration Profile:  

