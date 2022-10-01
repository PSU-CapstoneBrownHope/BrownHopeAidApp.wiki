# Frontend Documentation

## Folders 

| Folder | Contains | 
| --- | --- |
| __tests__ | test files |
| components | pages and page components |
| components/Partials | form and form fields |
| styles | css files |
| util | interfaces and functions useful to individual files. |

# How forms are created 

## Interfaces 

Forms are defined by the interfaces defined in the inputUtil.ts file.

```typescript
export interface IField {
  label: string,
  id: string,
  value: any,
  onChange?: ChangeEventHandler,
  readonly?: string,
  name?: string,
  placeholder?: string,
  type?: string,
  format?: string,
  autoComplete?: string
  hidden?: boolean,
  options?: string[],
  list?: string,
  disabled?: boolean,
  noEdit?: boolean,     // hide during editting
}
```

A form input field requires label, id, and string to be instantiated. All other fields are optional. Every field corresponds to an html attribute other than label, format, options, list and noEdit. For more information on html attributes visit the tutorials at [W3Schools](https://www.w3schools.com/jsref/dom_obj_attributes.asp). Options are used in select input elements, and define the list of options to choose form. noEdit is used when displaying a form, it is used to hide the username field when the user is changing their contact information. 

```typescript
/**
 * Interface for buttons on page
 * Please refer to https://getbootstrap.com/docs/4.0/components/buttons/
 * to change the bootstrapClass property correctly
 */
export interface IButton {
  text: string,
  bootstrapClass: string,
  disabled?: boolean,
  onClick?: MouseEventHandler,
  type?: string,
  hidden?: boolean,
  to?: string,  // note: this will only redirect to pages on site
}
```

The Button interface defines buttons that do three things redirect, submit, or change page interaction mode. When a button has a to attribute it defines the destination of the redirect on click. For submit button set type to submit. For a button to change a pages state, add an on click handler. Where to add each of these will be covered later ******ADD LINK******.

```typescript
export interface IForm {
  fields: IField[],
  buttons: IButton[],
  submit: Function,
  twoStageSubmit?: Function,
  onFocus?: Function,   // unique on focus functions for fields
  submitVerify?: Function, // set unique input verification to use
}
```

A form is defined by a list of fields, buttons, and a group of functions. Where form is submitted is defined in submit function. twoStageSubmit is used for email verification. Other functions are described in comments. 

## Util files 

each util file is used to define their related form. Here is an example of the previous interfaces implemented for the application status form: 

```typescript
// From src/util/appStatusUtil.ts
export const fields: IField[] = [
  {
    id: "first name",
    label: "First name",
    type: "textbox",
    placeholder: "First name",
    value: "",
  },
  {
    id: "last name",
    label: "Last name",
    type: "textbox",
    placeholder: "Last name",
    value: "",
  },
  {
    id: "DOB",
    label: "Date of birth",
    type: "textbox",
    placeholder: "mm/dd/yyyy",
    format: "date",
    value: ""
  }
]

export const buttons: IButton[] = [
  {
    text: "Check Application Status",
    type: "submit",
    bootstrapClass: "btn btn-success"
  }
]

// ...

export const form: IForm = {
  fields: fields,
  buttons: buttons,
  submit: sendApplicationStatusRequest,
  onFocus: onFocus
}

```

The submission function for application status is defined below: 

```typescript
/**
 * Sends app status request, for auto and non auto check
 * @param form form containing first, last and DOB 
 * @param afterSubmit function to run after in original file for state variables
 */
export const sendApplicationStatusRequest = async (form: IField[], afterSubmit: Function) => {
  try {
    const resp = await axios.post(routes.application_status, FormToHttpBody(form), { withCredentials: true });
    afterSubmit(resp);
  } catch (err) {
    console.error(err)
    alert("Failed to find application")
  }
};
```

Every submit function defined by a form has an afterSubmit function that is held by it's parent page. This will be touch on more in the *****LINK TO FORM REACT ELEMENT SECTION****. 

## React Elements

The partials used by every form are the functional components InputField, button which are used by the class component form. The form component contains the state and the functional components have props passed to them. This allows for less re-rendering. 







