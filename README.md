# Whose Cambridge do check-ins capture?

One account checked in **124 times** in Cambridge. That’s more than twice as often as the 60 least active accounts combined.

![Check-ins ranked by account. The ten most active accounts posted 760 of 1,871 check-ins. Sixty accounts posted once each.](docs/figure.png)

[Counts by rank (CSV)](docs/figure.csv) · [Maps and route analysis](mobility%20analysis.ipynb)

## A busy place or a regular visitor?

On Gowalla, people could record a visit by checking in. In the Cambridge extract from 2009–10, the median account posted just three times. With 191 accounts in all, a handful of regulars could make one stretch of street look unusually busy. Counting distinct visitors alongside visits would help tell the two apart.

## Between check-ins

I used OpenStreetMap roads, OSMnx and NetworkX to trace the shortest driving routes between successive check-ins for two accounts. The data tell us where someone checked in. They leave open which route they took, how they travelled and where they stopped along the way.

The notebook also compares check-in locations with how easily each street can be reached from the rest of the network.

The [Cambridge extract](Data/Cambridge_gowalla.csv) comes from Stanford SNAP’s Gowalla dataset. The chart data omit account IDs and coordinates.
