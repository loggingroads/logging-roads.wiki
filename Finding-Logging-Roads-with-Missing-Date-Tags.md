Here is an example Overpass turbo query that finds all roads missing the start_date within the current bounding box. You can run this at http://overpass-turbo.eu/

This example generates a list of way_ids to feed into to-fix

```
[out:csv(::id)];
(
  way[highway=track][access=forestry]({{bbox}});
  -
  way[highway=track][access=forestry]['start_date']({{bbox}});
);

out;
```


