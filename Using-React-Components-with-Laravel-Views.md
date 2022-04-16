# Referencing React Components from Blade files
Using laravel's blade files to load react components is a fairly straightforward process. The react components must be referenced from within a blade component which itself is referenced by a web route. 

![Screen Shot 2022-04-16 at 3 33 30 PM](https://user-images.githubusercontent.com/43118472/163687254-123ac837-032a-461a-a117-5b2c821ebfcd.png)

This image shows the indexOfTreatments.blade.php file. The only meaningful content within it is the reference _@extends('layouts.app')_ which references the app.blade.php file and makes indexOfTreatments.blade.php an extension of that file. This is done so that the sidebar and header will be included in the indexOfTreatments.blade.php file. 
The second important piece is the div with the id _treatment-overview-container_. That container file is the element id of the TreatmentOverviewContainer as declared at the bottom of that file.

![Screen Shot 2022-04-16 at 3 39 00 PM](https://user-images.githubusercontent.com/43118472/163687400-bce8da53-bcff-4c4c-bb04-2b18d68c1141.png)

Each top level react component must be given a unique id which is then referenced in the corresponding blade file. 

All top level react components must also be required in the virtual-wellness-project/resources/js/app.jsx file. If you take a look at that file you will notice that all of the required files are containers, which are the top level components in most cases. 

### Secondary React Components
Only the top level react components must be referenced in the corresponding blade files. If react component is being referenced by a top level react component then it does not need to be referenced in the blade file. This is also true for requiring files in the app.jsx file, if the component is referenced within a top level react component then it does not need to be required in the app.jsx file.


 