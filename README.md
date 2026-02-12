# JacEC  
Veronica Jude  
UMID: 50315233  
Jac version 0.9.14  

## Description  
The feature I added is a UI toggle button that basically when clicked on, switches the app UI between dark and light mode.     

## Installation Instructions  

- Download files from repository
- Have Jac installed using the instructions on the Jac website
- Create an environment variable for the Gemini API key:  
```bash
export GEMINI_API_KEY="your-key-here"
```
- Then start the development server:  
```bash
jac start main.jac
```

## How the Feature Works  
The feature works by clicking on the button that is near the sign out button. When in dark mode there will be a moon shape, and in light mode it will be a sun shape. The button appears after the user signs in and whichever theme the user chooses (dark or light) should stay after the user logs out and logs back in.  

## Relevant Code Location  
A third node was created (line 57) and there are two walkers (starting line 205) in the main.jac file. There are two methods at the end of the frontend.impl.jac file (starting line 137). In the frontend.cl.jac file, in line 13 the walkers were added, line 30 a variable for the theme changing was added, one of the added methods was called in line 41, method declarations were added (line 60-61), line 75 was modified, and line 85-92 the UI button was created (the sign out button code here was not modified). In styles.css, starting on line 167 light mode themes and the UI button style (line 276) were added.
