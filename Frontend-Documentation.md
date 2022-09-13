# Frontend Documentation

Each page is created from util files which describe the fields and buttons for the form. Below is a table listing the uses for each file.

| Folder or File | Use |
| ----|----|
| src/util | files with utility functions, and util files describing the form to be seen on each page |
| src/Components/Partials/Form.tsx| This file constructs the forms from other files in the folder |
| src/util/userFunctions.ts | contains the code for checking login status and logging out |
| src/util/inputUtil.ts | Contains interfaces for fields, forms and buttons along with general input utility functions| 
| src/styles | Holds fonts and css files |
| src/App.tsx | Contains the browser router used to serve pages, edit this to add new pages |
| src/components | Folder containing the .tsx files to create page elements | 
| src/__tests__ | Contains test files to be ran by using 'npm test' |
| public | contains visual elements to be served, and the html file the app is rendered into | 

# How forms are created 

