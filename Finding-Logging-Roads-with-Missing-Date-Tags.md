Here is an example Overpass turbo query that finds all roads missing the start_date within the current bounding box. You can run this at http://overpass-turbo.eu/

This example generates a list of way_ids to feed into to-fix.

```
[out:csv(::id)];
(
  way[highway=track][access=forestry](-8.407168163601076,8.4814453125,8.971897294083014,31.113281249999996);
  -
  way[highway=track][access=forestry]['start_date'](-8.407168163601076,8.4814453125,8.971897294083014,31.113281249999996);
);

out;
```

Searching by country
```
[out:csv(::id)];
{{geocodeArea:Democratic Republic of the Congo}}->.searchArea;
(
   way[highway=track][access=forestry](area.searchArea);
  -
  way[highway=track][access=forestry]['start_date'](area.searchArea);

);
out;
```

Finding Inaccurate Dates
```
[out:csv(::id)];
{{geocodeArea:Gabon}}->.searchArea;
(
   way[highway=track][access=forestry]['start_date'~"^before.*$"](area.searchArea);
  -
  way[highway=track][access=forestry]['start_date'~"^before 2000$"](area.searchArea);

);
out;
```

Finding "After" start dates that need updating
```
[out:csv(::id)];
{{geocodeArea:Democratic Republic of the Congo}}->.searchArea;
(
   way[highway=track][access=forestry]['start_date'~"^after.*$"](area.searchArea);

);
out;
```

Other tracks
```
[out:csv(::id)];
{{geocodeArea:Republic of Congo}}->.searchArea;
(
   way[highway=track](area.searchArea);
  -
  way[highway=track][access=forestry](area.searchArea);

);
out;
```

Unknown Roads
```
[out:csv(::id)];
{{geocodeArea:Democratic Republic of the Congo}}->.searchArea;
(
   way[highway=road](area.searchArea);
  -
  way[highway=road]['start_date'](area.searchArea);

);
out;
```
