
To utilize the departments munki-condition, you will want to create Entra ID groups (If they don't already exist) for every department that you would like to target a software title to in Munki.

### New Dynamic Entra ID Group:  

1. Enter a *Group Name*
2. Enter a *Group Description* (Optional)
3. Change the Membership type to *Dynamic User*
4. Click the *Add dynamic query* link to add the criteria  
<img src= "Images/New%20Departemnt%20Group.png" alt="New Departemnt Group" width="70%">  
    

For the query, enter something like this:
```(user.department -eq "Marketing") and (user.accountEnabled - eq True)```  
(Substitute the department name you want to match)  

<img src= "Images/New%20Departemnt%20Group%20Query.png" alt="New Departemnt Group" width="70%">  
