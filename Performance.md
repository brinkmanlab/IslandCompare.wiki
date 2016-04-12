As of March 24, 2016:
Can visualize at least 30 genomes without lag on visualization.<br>
Can visualize at least 32 genomes by switching the results backend from sqlite to postgres? (Im pretty sure this is all I changed....)

As of April 12, 2016:
Can visualize at least 40<br>
Made loading of genes occur async after rendering of rest of visualization

<br>
<br>
Found that parsnp throws an error when trying to build a tree with more than 30 genomes and only 2GB RAM...error dissapeared after i bumped VM ram to 3GB