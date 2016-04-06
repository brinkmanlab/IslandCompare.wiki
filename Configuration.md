# Configuration
There are currently 4 files that need to be configured in IslandCompare
1. settings.py
2. mauvewrapper.py
3. parsnpwrapper.py
4. sigihmmwrapper.py

## settings.py
### MEDIA_ROOT and STATIC_ROOT
These 2 variables need to be configured, for this app, media_root tells Django where to store and find user input data. Static_root tells Django where to store and find static files such as css, js, and images.

### Email (Optional)
For email to be sent on job completion this needs to be configured. 
SEND_EMAIL should be set to True once this is configured

## mauvewrapper, parsnpwrapper, and sigihmmwrapper
<s>These files generally need to be told what their apps paths are, their executable, and their output files</s><br>
Moved this to Djangos settings.py file

### Visualization
The settings for the visualization ie sequence width can be found in alignervis.js
The colours of the svg elements of the visualization can be found in the css file linearplot.css