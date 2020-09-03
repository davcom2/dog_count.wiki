# Deduplication strategy

Notes:
- The data set is quite large for my laptop
- some sort of matching based on similarity of fields would be ideal, but it will be very slow because of the large data size
- currently, multiple rows with the same information occur for some reason (particularly from savsnet).

First steps:
- sort by microchip number
- define a subset of the data for prototyping solution
- reduce the data set by selecting unique rows only (note that matlab treats NaT [not a time] as unique, so don't apply 'unique' to this column.
- On a subset of 1M rows, data set is reduced 650K
