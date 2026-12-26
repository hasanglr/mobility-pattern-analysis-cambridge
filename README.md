# Whose Cambridge do check-ins capture?

One account checked in **124 times** in Cambridge. That’s more than twice as often as the 60 least active accounts combined.

![Check-ins ranked by account. The ten most active accounts posted 760 of 1,871 check-ins. Sixty accounts posted once each.](docs/figure.png)

[Counts by rank (CSV)](docs/figure.csv) · [Maps and route analysis](mobility%20analysis.ipynb)

## A busy street or a regular visitor?

I wanted to see how much of a journey I could piece together from the places people chose to share on Gowalla. The first thing I checked was who was doing the sharing.

I counted 1,871 check-ins from 191 accounts in Cambridge in 2009–10. The median was just three per account. One person returning to the same café each morning could make it look as busy on a map as a café visited by a different person every day.

## The gap between two pins

For two accounts I took consecutive check-ins, matched them to the nearest junctions on the OpenStreetMap driving network and used **OSMnx** and **NetworkX** in Python to find the shortest route by road length. The records can’t tell us whether either person drove, let alone which way they went.

I also mapped **closeness centrality** to compare popular check-in locations with streets that are easy to reach from the rest of the network.

The [Cambridge extract](Data/Cambridge_gowalla.csv) comes from Stanford SNAP’s Gowalla dataset. The chart data omit account IDs and coordinates.
