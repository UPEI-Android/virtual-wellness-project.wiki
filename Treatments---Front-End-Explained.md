# Treatment Pages
There are essentially three aspects of the treatment aspect of the Virtual Wellness App: the index of treatments, create treatment form, and show individual treatment page.

## Index of Treatments
<img width="1072" alt="Screenshot 2022-04-19 at 9 43 36 PM" src="https://user-images.githubusercontent.com/71022432/164124549-c2f8d270-b723-441f-ae3e-917071028179.png">
This page is a list of the treatments assigned for this specific user. When a patient is logged in they will only be able to see their own treatments. Along the top, there are three filters, All, Active, and Completed. When clicking on these buttons, you are altering the _local_ state of the component and it is showing and filtering the treatments it had pulled from the database upon rendering the page. From here you may also navigate to create treatments on a different page, or delete treatments from the list (there is an edit button for which the code has been commented out as it has not been implemented).

This page is composed of many components - in high level to lower level order:
* TreatmentOverviewContainer
* TreatmentOverview
* TreatmentList
* NoTreatments
* TreatmentFilters

###TreatmentOverviewContainer
This component contains the 

## Create Treatment
<img width="1142" alt="Screenshot 2022-04-19 at 9 42 40 PM" src="https://user-images.githubusercontent.com/71022432/164124147-3d5d4e9d-2359-4118-9979-fff4f1ed3032.png">

## Show Treatment
<img width="1090" alt="Screenshot 2022-04-19 at 9 43 44 PM" src="https://user-images.githubusercontent.com/71022432/164124368-17543876-6eae-427b-b250-1cf6c73b5dc9.png">

## Edit Treatment - To Be Implemented