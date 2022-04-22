# Treatment Pages
There are essentially three pieces of the treatment aspect of the Virtual Wellness App: the index of treatments, create treatment form, and show individual treatment page. These three pieces are represented in laravel blade views which can be found in the views folder under treatmentViews. These views help to control what type of user has the correct privileges to access the page. Each view is also an extension of the general layout, which includes the side bar and top navigation. If you wish to create more views you may follow the same extension format.

## Index of Treatments
<img width="1072" alt="Screenshot 2022-04-19 at 9 43 36 PM" src="https://user-images.githubusercontent.com/71022432/164124549-c2f8d270-b723-441f-ae3e-917071028179.png">

The above page is a list of the treatments assigned for this specific user. When a patient is logged in they will only be able to see their own treatments. Along the top, there are three filters, All, Active, and Completed. When clicking on these buttons, you are altering the _local_ state of the component and it is showing and filtering the treatments it had pulled from the database upon rendering the page. From here you may also navigate to create treatments on a different page, or delete treatments from the list (there is an edit button for which the code has been commented out as it has not been implemented).

This page is composed of many components - in high level to lower level order:
* TreatmentOverviewContainer
* TreatmentOverview
* TreatmentList
* NoTreatments
* TreatmentFilters

The current format of the treatment is a checkbox where you have completed a treatment or not, this implements the treatments table in the database, but NOT the rules database. The intention was to implement the treatment rules, but due to a lack of time this was left out. As it stands, the treatment is_completed value is either a 0 or 1, but once the treatment rules are implemented (see create treatment for a better visual), is_completed represents how many treatments are done out of max_occurences (in the rules table). So this checkmark system would have to change to a button system, where the button would increase the value of is_completed until it reached the value of max_occurences. This could be displayed as a progress bar showing 2/7 alongside for example(is_completed/max_occurences).

### TreatmentOverviewContainer
This component is the overall parent component, which actually means it is quite simple, due to redux, this container has to exist, and so the only thing you will find in this component is the TreatmentOverview component.

### TreatmentOverview
This component is still high level, it renders the container which is the rectangular shape you will see on the screen which will hold further information on the page. This is where we must check if there are any treatments in the list, if there are, the list is rendered, if not the NoTreatment component is rendered. This has a number of functions within it that were previously used but are no longer used, they are left as a reference in case they prove useful for future use.

### NoTreatment
This is a simple component as it renders an SVG file and a line to indicate to the user to add a treatment.

### TreatmentList
This is the most important part of the treatment index. Here we are able to delete treatments also referenced as "todos" and filter them according to our three filters "all, active, completed". Essentially though, the treatment list, maps through the array of treatments pulled from the database and shows the treatments based on the filter selected, the default of which is "all". Each treatment list item is a link to the individual treatment, the link is created by passing the selected treatment's id.

This contains a deleteToDo function and the todosFiltered function. These are the two items that require that we have a local state. Initially when set up, the user had to refresh the page after checking off, deleting a treatment, or adjusting the filter, the local state ensures that we don't need to do this. There may be a simpler way to do this. Reloading the page with a command after does not work on the deployed version as it reloads at the same time it is retrieving data. 

### TreatmentFilters
This component is the button group for our three filters. It allows us to click the button and set the filter. Three items are passed as parameters (props) the filter, the setFilter method, and the list of all of the treatments for the user.

## Create Treatment
<img width="1142" alt="Screenshot 2022-04-19 at 9 42 40 PM" src="https://user-images.githubusercontent.com/71022432/164124147-3d5d4e9d-2359-4118-9979-fff4f1ed3032.png">

This is the view where a user would create a treatment to be added to the database under their id. This would then be visible in the list.

This form has two components:
* CreateTreatmentContainer
* CreateTreatment

The container is rendered in the blade view in the views folder as it holds the non-container component. 

This form has 2 important aspects to it. You can get a better understanding of this by viewing the database tables. A treatment is composed of "treatment" and "rules". The treatment is the name and description and such, and the is_completed value mentioned previously. The way it has been implemented currently only sets these treatment values to the database (not the rules). The dropdowns, input boxes and such have been created in the form, but they are basically not connected to anything. This is an aspect of the project you will have to implement. The redux management has already been created for the rules, and so if you follow a similar pattern to the treatments redux formatting, you should be able to implement the execution of the rules aspect of the form. Again, as it stands **the inputs pertaining to rules will not record to the database**.

This form does not currently have validation of the values, this will need to be implemented to ensure erroneous values are not entered into the form such as empty fields, or special symbols etc.

## Show Treatment
<img width="1090" alt="Screenshot 2022-04-19 at 9 43 44 PM" src="https://user-images.githubusercontent.com/71022432/164124368-17543876-6eae-427b-b250-1cf6c73b5dc9.png">

This view contains:
* TreatmentContainer
* Treatment

The container holds the treatment because of the redux setup as mentioned previously. The treatment component is passed the id of the treatment that is requested to render. 

This is the view you will see when a user clicks on a treatment within the list, or by entering the url directly including the treatment id. This is a very simple version with just the name and description as is a part of the treatment table of the database. This could definitely be expanded upon to include the associated rules and and further visuals you might find useful. 

## Edit Treatment - To Be Implemented
This has not yet been implemented but has been generally set up to be implemented.

There will be two components:
* EditTreatmentContainer
* EditTreatment

Currently the EditTreatment component is just a copy of the createTreatment component without the local state additions. What this _should_ do, is pull up the treatment and its rules from the database and have them in the form already. There should be a button to save changes, instead of creating a treatment, and the new values would overwrite those in the database. There should be validation of the values entered. The redux side is set up to save/edit values as well, and so the implementation really just needs to be done on the view/component side. 

There is an edit button that goes alongside the delete button, it is currently commented out in the TreatmentList component. It must be uncommented and a function must be created to access this edit treatment form through the button.  