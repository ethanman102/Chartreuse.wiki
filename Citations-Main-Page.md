# Citations
This page houses the resources we used to build Chartreuse. There are also citations within the code files (specifically near the actual code we used).

The following pages house citations from those specific sources. This separate page is meant to organize the citations and not clutter a single wiki page.
* [Stack Overflow](https://github.com/uofa-cmput404/f24-project-chartreuse/wiki/Stack-Overflow-Citations)
* [AI/LLM](https://github.com/uofa-cmput404/f24-project-chartreuse/wiki/AI-LLM-Citations) 

The following page contains all the citations related to Django and the Rest Framework because there are many of them.
* [Django and REST Framework related](https://github.com/uofa-cmput404/f24-project-chartreuse/wiki/Django-and-REST-Framework-Citations)

***
## Bootstrap-related Citations 
#### Citation 1
This https://getbootstrap.com/docs/5.3/getting-started/introduction/ helped step up bootstrap for the project. This was used in chartreuse/templates/base.html and the resulting CSS and HTML files that will be made for the site

#### Citation 2
Used Bootstrap Icons (Community) for icons on the site -- edited in Figma, Bootstrap Icons v1.11.0, https://icons.getbootstrap.com/, September to December 2024.

#### Citation 3
Used Bootstrap Documentation https://getbootstrap.com/docs/5.0/components/navs-tabs/ for tabs and nav bars to construct a tab navaigation bar in chartreuse/templates/profile.html using one of their examples.

#### Citation 4
Used Bootstrap Documentation (https://getbootstrap.com/docs/5.3/components/navbar/#image) for using images in the navigation bar in base.html. 2024-10-10

#### Citation 5
Used Bootstrap icons (the ones in their Figma package) to create the icons for our app. This is the link to their website library of them: https://icons.getbootstrap.com/. Colours were changed so they fit our colour scheme. Used throughout Sprint 1 and 2: September 9, 2024 to October 29, 2024

## Other Citations
#### Citation 1
This https://www.w3schools.com/python/python_json.asp helped with figuring out how to put a string into a JSON object. 
This was used in chartreuse/api_handling/users.py to convert a string into a JSON object.

#### Citation 2
This https://www.geeksforgeeks.org/how-to-open-an-image-from-the-url-in-pil/ helped with understanding how to open an image from a URL in PIL. This was used in chartreuse/api_handling/users.py to open an image from a URL.

#### Citation 3
Used this YouTube Video https://www.youtube.com/watch?v=dXkmPAnqnTE (Posted August 27, 2020) to learn how to use different generic views (specifically Detail View) and learn the theory of thing's it overrides. Used in chartreuse/views.py.

#### Citation 4
Used https://www.youtube.com/watch?v=hA_VxnxCHbo&t=570s Youtube video by the user: The Dumbfolds (Accessed October 7, 2024) For helping how to write Django views tests and testing their logic. This idea was used in test_project_views.py for the whole document.

#### Citation 5
Referred to this forum post https://talk.commonmark.org/t/beyond-markdown/2787 (Posted April 2018) to understand what CommonMark is and its differences from Markdown. Used for post-view.py, views.py, add_post.html, and homepage.html. 2024-10-16. NOTE: not applicable to Part 1

#### Citation 6
Used https://github.com/commonmark/commonmark.js, which is a commonmark JS package. Used to parse and render CommonMark for the project. Code from the repo's README are found in test.html and cm_render.js. 2024-10-17 to 2024-11-01.

#### Citation 7
Referenced the Heroku lab from class to set up our node: https://uofa-cmput404.github.io/labsignments/heroku.html#phase-two-heroku

#### Citation 8
Referenced the Django lab from class to create HTML pages and setting up Django pages: https://uofa-cmput404.github.io/labsignments/django.html. Used throughout Sprint 1: September 9, 2024 to October 20, 2024 

#### Citation 9 
Referenced the Pelican lab from class for media screen queries in CSS so HTML elements in the project could be resized for smaller screens: https://uofa-cmput404.github.io/labsignments/pelican.html. Used in Sprint 2: October 25, 2024.

#### Citation 10
Referenced mdn web docs for media queries in CSS, https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries, 2024-10-25. 

#### Citation 11
Looked up querySelectorAll() for JS on mdn web docs, https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll, 2024-11-02

#### Citation 12
Used Django's documentation for setting/rendering/displaying times in aa different timezone. Used template tags to render time to MST (in base.html), https://docs.djangoproject.com/en/5.1/topics/i18n/timezones/, 2024-11-20.

#### Citation 13 
Used Wikipedia to find the correct name for Edmonton's timezone as a *tz database* name, https://en.wikipedia.org/wiki/List_of_tz_database_time_zones, 2024-11-20.