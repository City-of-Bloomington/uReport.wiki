##Selecting a Department 
Features: Dropdown, automatically selects the person's dept who is logged in.
Relationships: Currently when you select a department, the Assignment field dropdown changes to reflect people in this department. In addition the default person for that department is selected.
Notes: You don't want the full list of people and it's easiest to split up that list by department. In addition, selecting a default person per department allows for the person opening the case to not have to know each department's work flow.

##Category
Features: Dropdown, required. Currently there is a dropdown of categories based on your department, the list is editable under My Account. The more categories button links to a list of all categories. We thought about adding a description to each category, but it appeared too cluttered and difficult to navigate the list.
Relationships: Additional fields are associated with different categories. Each category is associated with a department.
Notes: There's been a request to associate a category with a specific person instead of a department. This would help in use cases where a specific person always takes care of certain issues. It became difficult to create an interface that allowed for both this possibility while also maintaining a default person per department. Changing the category would change who the assigned person was, then if you needed to change it again, it became a mess.

## Location
Features: Button that leads to a form where you can look up an address or street from GIS.Once chosen, a list of cases associated