# Coding Style

This section is about the coding style which we use in XLD Frontend. The main frameworks used in frontend are React, 
Ramda, Redux and Redux-saga 

## Container vs Component

### Container

Container is getting a data from Redux store. We use it for aggregated components, like layouts or fully isolated 
components which can be used in any place of the application independently, like context menu. 

### Component

Component is a stateless and business-logic free element which is designed only to render html and call callbacks. If you 
have any business logic it has to be placed in Redux-saga. If you need to have the same but transformed data from Redux 
store to several components you can keep that logic in services or utils, but not in the component itself. Having the 
logic in the component makes it less reusable, brittle to extend and harder to test.

### Styles for components/containers

Whenever we create a component which requires any kind of styling we are giving to the file name and to the class name 
the same name. That helps to navigate through the code faster and keep code more organized. The style file resides in 
the same folder as component/container.   

## FP and Immutability

We are fans of functional programming and immutable code. The whole application is following this approach. There are 
only few places where we use keyword `let`. Most of the cases this is disallowed, if you need to use it then you are 
doing something wrong and there is a way how you can do it differently. Yes, in exceptional cases you can do it only 
with `let` and sometimes for code performance. But for the rest is just a misuse.

## Ramda

Ramda is the great tool to keep the code immutable and follow best practises from functional programming. You can 
find a lot of from this framework to achieve it. There are some cases when it is not there. If you are missing it and 
you want to create something generic on top of that, please add it to `ramda-utils.js`. We already have some functions
there which we extensively using across the project. 

## Redux

Redux is like a database where you save the data for the components to render it. Same way you communicate between 
components by clicking on the button and expecting to see the result on the another panel. 

### Redux actions
Redux reducers are triggered at any sent action. That means that several reducers can process the same action.
To avoid unexpected clashing of action processing we started using unique names. The example of it looks like that:

```javascript
const TASK_PREVIEW_CREATE = 'taskPreview/CREATE';
```

### Redux reducers
By default reducers are verbose and they are violating our linting rules. We are following the best practise to keeping
the complexity of the function not higher than 3. This means that there should be not more than 3 conditions inside 
of the function otherwise it becomes too complex. So having too many cases in switch will violate that rule. 

Example of a reducer

```javascript
export const contextMenuReducer = composeReducer(
    prepareToShowContextMenu(entitiesActions.PREPARE_TO_SHOW_CONTEXT_MENU),
    show(contextMenuActions.SHOW),
    hide(contextMenuActions.HIDE),
    stateIdentity
)(initialState); 
```

There are some predefined action function builders which are commonly used, like `stateIdentity`, it means that if no
action was applied, the state shoud not be modified. `composeReducer` is function which build the whole reducer. 
To create your own function you need to use `actionReducer`: 

```javascript
const prepareToShowContextMenu = actionReducer((state, action) => ({
    ...state,
    id: action.id,
    options: action.options,
    show: false,
    target: action.target
}));
```

All these methods are residing in `reducer-utils.js`.

When you are defining some state which can be quite massive, better to keep it inside of other file and name it as 
i.e. `user-initial-state.js`. It makes the code more readable 
