Welcome to the Hunter wiki! where the whole journey of this project will be documented just to have a written idea of progress.

## Bird eye view

First, jupyter notebook will be created (because it allows testing script block by block for each company career website). After finishing all the companies in their respective blocks all of that will be transferred to a single python file which can be executed at once by gh-Actions.

Then comes the next part where a website using the `.json` file will be displaying all the results. The website will be minimal with the lowest possible bundle size and hence fast to load with the least decorations and no libraries. A standard kind of colour palette will be used with a very faint creamy background (instead of plain white) and purplish blue for the links.

However, creating a calendar view, sounds a little bit heavy on the light, fast and no library ideology laid out till now.

### What's going on?
All of the websites aren't parsable simply as they are using javascript for filling the results on their page which makes it necessary to render them in order to read that value. Right now some Google-fu shows that selenium can be used in these cases.  
***
[5 Jan 2022]  
Websites which needed rendering can be parsed now and many websites have been found to be having a request for calling `.json` data consisting of job details which help keep scraping light on resources.
