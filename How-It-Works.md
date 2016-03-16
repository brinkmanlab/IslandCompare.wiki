# The Backend of IslandCompare uses the Django framework. 

## urls.py
When users enter a url (address) Django checks the urls.py file stored in the project (IslandCompare) directory
From there it tries the find a match and then does more things depending on what it matches with. In the case of IslandCompare there is only 1 entry. It directs Django to check the urls.py in a different directory (genomeCompare). From there, if it matches any of the entries, it will execute that function. For IslandCompare, these functions all exist in views.py.

## views.py
This would normally be the controller in MVC. These are the functions that are called when a user enters a url belonging to the site. Here either HTML or JSON is returned to the user. I use the render function when I want to return HTML, this finds the corresponding html file in the templates directory, replaces any variables within that templates file with any given to the function, and returns it to the user. (Django uses its own syntax to set variables within HTML files and render allows the programmer to pass in a dictionary to replace these variables.) 

# The Frontend of IslandCompare uses a mix of css and js libraries

## Almost everything
Foundations (zurb), DataTables, and jQuery were used to build almost everything in IslandCompare.

## Visualizations are rendered using the d3.js library and alignervis.js (A library written to abstract and use d3.js to create the visualizations)

### alignervis.js
The idea behind alignervis.js was that rendering a visualization would be handled by 1 javascript object (MultiVis). 
Within the MultiVis object is a Backbone Object. This object contains a list of all the sequences and homologous regions needed by the MultiVis object to render the visualization. It contains functions such as:

retrieveJsonAndRender(url,referenceToMultiVisObject) which retrieves the required JSON from the backend to build the visualization. (This function puts less work on the client and more work on the server)

parseAndRenderBackbone(backboneFile,multiVis,genomeData,treeData,isFixedScale) also constructs the needed backbone object and renders it. genomeData and treeData are optional parameters, genomeData adds GIs and genes to the visualization and treeData constructs the tree. backboneFile is a url used to retrieve the mauve backbone output file. isFixedScale is optional and by default is set to true. It fixes the scales of the sequences.
This function is no longer used in IslandCompare as it puts more work on the client. retrieveJsonAndRender puts this work on the server instead.

The Backbone Object contains Sequence objects which contains a sequences length, name, genes (and their positions) and gis (and their positions)

The Backbone Object also contains HomologousRegion objects which contain the start and end positions of homologous regions on 2 sequences. Which 2 sequences depends on the array backbone within Backbone. It is in the form this.backbone[firstSequenceIndex][secondSequenceIndex]=HomologousRegion List. There is a function in the backboneobject to help in creating and adding homologousRegions