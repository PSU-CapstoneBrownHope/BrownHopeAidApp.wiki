# Refactoring Work

This page contains the research performed to refactor the frontend. The goal is to ask questions, aggregate notes and resources and then distill them into answers that can be translated into actionable issues. 

## QUESTIONS TO ANSWER:
1. What is the best practice for structure? [Notes](#Structure)
2. How do we optimize performance? (i.e. don’t rerender whole page as much) [Notes](#Optimization)
3. What components could be replaced with bespoke react assets?
4. What bootstrap classes could be used to assist in making appearance more consistent?
5. JSX Element or React.Component better for optimization?
6. How to incorporate props more effectively?
7. How can we switch from inheritance to composition? [Notes](#Composition)
8. What is difference between Props and State? [Notes](#Props)
9. What CSS classes can be renamed? 
10. How can Forms be Improved?

## NOTES:

### Structure:
- Create reusable input fields and buttons separate from form.
- Remove loop to create fields and buttons? Seems best practice is to create each page from the elements present so a loop may be causing optimization issues (look into more).
- Change components to views, have folder for each page with page and form in separate files. 
- Separate Utils by what they do i.e. are they dedicated to a single page or a more general util?
- Use of "this" keyword and moving functions back into their base page class. 
- Generalize calls to backend

### Optimization:
- Wait to update form state until a field is blurred or form is submitted. This could help with cursor and scroll positions as well, preventing unnecessary re-rendering. 

### Props: (Insert Image from ReactJs Props children)
- All props can be passed in by just putting them in side like a html attribute, or for children, just by wrapping them like an html element
- Props are passed in like a function parameters, and state is like variables inside of a function
- Props like state, will cause a re-render when used to update information on the screen. This could be another reason to use the on blur method. 


### Composition:
- Some components don’t know their children ahead of time, so using children props to pass children directly into their output
- Don’t inherit, specialize. Have a specialized component call the base component with the needed props. 
- Inheritance is absolutely not recommended so getting away from this is a very high priority

### Forms: 
- Set form state with a partial state so it merges only changed elements
```javascript
this.setState({
  [name]: value
});

// Is Equivalent

var partialState = {};
partialState[name] = value;
this.setState(partialState);
```

 


## ANSWERS:

## RESOURCES: 
- [Composition vs Inheritance](https://reactjs.org/docs/composition-vs-inheritance.html)
