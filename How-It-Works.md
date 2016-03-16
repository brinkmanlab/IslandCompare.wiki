# The Backend of IslandCompare uses the Django framework. 

## urls.py
When users enter a url (address) Django checks the urls.py file stored in the project (IslandCompare) directory
From there it tries the find a match and then does more things depending on what it matches with. In the case of IslandCompare there is only 1 entry. It directs Django to check the urls.py in a different directory (genomeCompare). From there, if it matches any of the entries, it will execute that function. For IslandCompare, these functions all exist in views.py.

## views.py
This would normally be the controller in MVC. These are the functions that are called when a user enters a url belonging to the site. Here either HTML or JSON is returned to the user. I use the render function when I want to return HTML, this finds the corresponding html file in the templates directory, replaces any variables within that templates file with any given to the function, and returns it to the user. (Django uses its own syntax to set variables within HTML files and render allows the programmer to pass in a dictionary to replace these variables.) 

# The Frontend of IslandCompare uses a mix of css and js libraries

## Most of the site (not the visualizations) uses Foundations(zurb) and jQuery

## Visualizations are rendered using the d3.js library and alignervis.js (A library written to abstract and use d3.js to create the visualizations)