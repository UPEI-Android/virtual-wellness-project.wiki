Useful links to begin learning Redux: https://www.youtube.com/watch?v=9boMnm5X9ak&list=PLC3y8-rFHvwheJHvseC3I0HuYI2f46oAK

Redux is the standard state management solution for React apps. It can have multiple types of structures, the version in this project is the most simplified. All redux files are found within app/resources/js/component/store. There are three types of files, Actions, Types, and Reducers. 
### Types
The Types files contain a list of possible actions that could be made regarding sending or receiving data. Ex: LIST_USERS refers to an api call to get the list of all users. 
### Reducers
The reducer files contain the declaration of the lowest level in the state management. Each file contains an 'initial state' object declaration that consists of 3 variables, _loading_, _error_, and the data of interest. The rest of the reducer file consists of a large switch statement, each case corresponds to a **type**. The **type** is set in the actions file when a call is made. Each case sets the state variables corresponding to what is needed. Eg: in the case of **LIST_USERS_SUCCESS** the list of all users is assigned to the _users_ variable in the state, _loading_ is set to false, and _error_ is set to an empty string. 
### Actions
The actions files contains the api calls and a react property called **dispatches**. Dispatches consist of two parts, a type and a payload, The type corresponds to a specific **type** in the Type files and the payload is whatever data the api call returns. When an api call is made the type is set to a corresponding **type** such as SHOW_USER for the case of retrieving one user from the backend. The payload is then set to the api response, in the case of SHOW_USER_SUCCESS the payload is set to a json object containing the user in question. If the call fails the payload would be the error message. 
### Special File: RootReducer
The root reducer file is the last step in the redux state management. All of the different reducer files are combined into a single object and the added to a **store**. 


## Accessing State
There are two steps to accessing the state object in a file. The initial step is to subscribe the react component to the **store**. This is what the "Container" files do, in each container object there is a **Provider** that is given a store as a parameter. The Provider is then wrapped around the lower level component that contains the actual logic and html formatting. 

Using accessing the UserProfile.jsx component as an example: the blade file userprofile.blade.php references the UserProfileContainer.jsx which contains a Provider. The UserProfile component is then called on within the Provider element as shown below.

![Screen Shot 2022-04-16 at 9 56 49 AM](https://user-images.githubusercontent.com/43118472/163675827-c89c9d22-dab1-4e91-97b0-42b3de57e1dc.png)

The UserProfile element then contains two functions that are standard to all lower level components. These functions are mapDispatchToProps, and mapStateToProps. These functions are then connected to the UserProfile component using a react function called connect. This allows the dispatch and the state to be referenced as props in UserProfile and provided to components called within UserProfile. 

![Screen Shot 2022-04-16 at 10 00 08 AM](https://user-images.githubusercontent.com/43118472/163675934-9a20f265-0cc8-493e-81ba-8d25a3abe5e7.png)
![Screen Shot 2022-04-16 at 10 08 10 AM](https://user-images.githubusercontent.com/43118472/163676162-af07f3e1-7209-430f-9352-40a1e6582d70.png)

The above images show the UserProfile.jsx, on the left is an example of how the mapDispatchToProps and mapStateToProps are connected to the UserProfile component. On the right shows how the dispatch and state from mapDispatchToProps and mapStateToProps are referenced in the declaration of the UserProfile component. The useEffect hook is used here as it calls the dispatch getUser() once when the component is mounted thus providing the state of the user whose profile is being accessed. 
