
### Create New Dynamic Entra ID Group(s):      
Navigate to the **Groups** section in the Entra or Intune portal. Click the **New Group** button to start process of creating the new dynamic group(s).  
- Leave the **Group type** as Security
1. Enter a **Group Name** (Hopefully you have a naming convention that you are following)
2. Enter a **Group Description** (Optional)
3. Change the Membership type to **Dynamic User*
4. Click the **Add dynamic query** link to add the criteria  
<img src= "Images/New%20Departemnt%20Group.png" alt="New Departemnt Group" width="70%">  
    

For the query, enter values that will match what you are looking for. Here are a few example that would work for the Munki-Conditions:    

**Dynamic Query based on the Department of users:**  
```(user.department -eq "Marketing") and (user.accountEnabled - eq True)```  
(Substitute the department name you want to match)  
  
**Dynamic Query based on the Country of users:**  
```(user.country -eq "USA") and (user.accountEnabled -eq True)```  
(Substitute the country you want to match)  
  
**Dynamic Query based on the Office of users:**  
```(user.physicalDeliveryOfficeName -eq "Headquarters") and (user.accountEnabled -eq True)```  
(Substitute the office name you want to match)  
  
**Dynamic Query based on the Title of users:**  
```(user.title -eq "Designer") and (user.accountEnabled - eq True)```  
(Substitute the title you want to match)  
  
  
I like to include the account status in dynamic queries. That way, when people leave the organization and their account gets disabled, they will automatically fall out of the scope.  
  
  
If you have your query, you can click the **Edit** button on the top right of the **Rule syntax** field and paste it directly there. No need to enter the propertied line by line. You can click the **Validate Rules** tab if you want to check your work.  
  
<img src= "Images/New%20Departemnt%20Group%20Query.png" alt="New Departemnt Group" width="70%">    

Once satisfied with the rule, click the **Save** button to return to the previous group creation screen. Then click the **Create** button for the new group to be active.  
<img src= "Images/Create%20Button.png" alt="New Departemnt Group" width="150">  
    
As with all things Entra ID, it might take a minute or two to process the new dynamic group and populate the membership based on your rules.  
    
### Microsoft documentation on Dynamic Groups:  
- [Create or update a dynamic group in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule)  
- [Dynamic membership rules for groups in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)  
- [Validate a dynamic group membership rule in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-rule-validation)  
- [Create simpler, more efficient rules for dynamic groups in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-rule-more-efficient)  
- [Change static group membership to dynamic in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-change-type)  
    

