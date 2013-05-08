##Assignments
Currently the default person to assign a new case is whoever is signed in creating the case. When you select a department, the Assignment field dropdown changes to reflect people in this department. In addition the default person for that department is selected.

We don't want the full list of people and it's easiest to split up that list by department. In addition, selecting a default person per department allows for the person opening the case to not have to know each department's workflow.

There's been a request to associate a category with a specific person instead of a department. This would help in use cases where a specific person always takes care of certain issues. It became difficult to create an interface that allowed for both this possibility while also maintaining a default person per department. Basically, we were asking the dropdowns to select a person to behave in two ways - one to select a default person per department, and again to select a default person per category. It became to messy, so we dropped the feature.

##Locations
Currently we only accept text-based locations on the add new case form. We'd like to add the ability to add locations via a map as well. We currently have a problem trying to search for locations without a specific address to point to. 

We need to be able to search for locations based on both a text string, as well as a radius on a map. Being able to maintain both is complicated and a plan for this hasn't been finalized.