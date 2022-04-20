# What is it?
React components form the basis of the front end design aspect of the virtual wellness app. A component is an item that can be separated out however minutely is convenient, so that it can be reused and easily placed in different parts of the code. For example, you might have a page component, a list component, a list item  component. The page component would contain a list component (or multiple) and list component would be made up of list item components. In this way each piece of code is packaged up and ready to be inserted. React files will have the .jsx extension, although you can still use react with a .js extenstion.

# Useful Links for Learning
The following link was the most useful for learning react especially when embedded in Laravel. I recommend paying for the subscription and making use of it. 
https://laracasts.com/series/beginning-react

# Where are the components?
The components are found within the project resources folder under resources > js > components.
Components must be rendered in order to view them on the page. The app.jsx file contains information regarding the components to be rendered as pictured here:

<img width="794" alt="Screenshot 2022-04-19 at 9 03 18 PM" src="https://user-images.githubusercontent.com/71022432/164120578-e2646a97-31e2-449a-a645-2dbecc986f15.png">

The Example component came with the original framework in order to display the React aspect of Laravel, feel free to experiment in rendering this component on various pages.

You'll notice that the container components are rendered in the app.jsx file  but a lot of other component files that exist within the components folder are not listed in the file. This is because when a component contains other components, only the top-level or parent component needs to be listed in the app.jsx file.

# React and State Management
When looking through the react component you may notice that "state" is used frequently. In a react component there are two types of state, local state and redux. Redux state management handles the state of database data, while local state is the immediate state of a component as the user interacts with it. Some components require redux, local state, both, or none. 

# React Component Structure
A react component closely resembles the class structures that you may have seen in class at UPEI except that we are using _functional_ components as opposed to _class_ components in this design. You will notice that each component first contains the import statements similarly to a java class, followed by the declaration of the component.
The following is an example of that in the CreateTreatment component.

<img width="521" alt="Screenshot 2022-04-19 at 9 17 16 PM" src="https://user-images.githubusercontent.com/71022432/164121681-211ded28-797e-4e89-b1ae-c8bf234f2abd.png">

The structure is as follows:
`
    import Name from Location;

    function componentName (props) {
        /* any declarations of state or variables */
        function internalFunctionName1(param){
        /* maybe a return statement or whatever it is doing */
        }
         function internalFunctionName2(param){
        /* maybe a return statement or whatever it is doing */
        }
        return (
        /* this is where the data for the component is put together in what you actually want to be rendered using your classic html*/
        )}
        const mapStateToProps = state => {
          return {
             dataName: state.dataToPass
          }
        }
        const mapDispatchToProps = dispatch =>{
            return {
                getSomething: () => dispatch(getSomething()),
            }
        }
    export default connect(mapStateToProps,mapDispatchToProps)(ComponentName)

    if (document.getElementById('component-name')) {
        const element = document.getElementById('component-name')
        const props = Object.assign({}, element.dataset )
        ReactDOM.render(<ComponentName {...props} />, element);
    }`

So while the return and variables might be straight forward, what is this portion at the bottom? the mapStateToProps and mapStateToDispatch and the export default connect line are all aspects of redux and passing variables to and from the database which is described in detail in our Redux Section. 

As for the section "if (document.getElementById('component-name'))" and so on, this is how we actually render the component. This is also described in the "Using React Components with Laravel Views" Section of the Wiki. 



