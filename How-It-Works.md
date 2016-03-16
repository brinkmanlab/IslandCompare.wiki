# IslandCompare uses the Django framework. 

## urls.py
When users enter a url (address) Django checks the urls.py file stored in the project (IslandCompare) directory
From there it tries the find a match and then does more things depending on what it matches with. In the case of IslandCompare there is only 1 entry. It directs Django to check the urls.py in a different directory (genomeCompare). From there, if it matches any of the entries, it will execute that function. For IslandCompare, these functions all exist in views.py.

