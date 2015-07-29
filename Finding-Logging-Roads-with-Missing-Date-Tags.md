Here is an example Overpass turbo query that finds all roads missing the start_date within the current bounding box. You can run this at http://overpass-turbo.eu/

This example generates a list of way_ids to feed into to-fix.

```
[out:csv(::id)];
(
  way[highway=track][access=forestry](-29.758181934014765,-3.1640625,16.13026201203477,58.359374999999986);
  -
  way[highway=track][access=forestry]['start_date'](-29.758181934014765,-3.1640625,16.13026201203477,58.359374999999986);
);

out;
```


