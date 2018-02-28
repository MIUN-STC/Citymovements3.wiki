A blob filter does not give a id to a blob, only coordinate.
To be able to compare history and now, a persistent id attached to a blob is required.

Let targets have the coordinates from the blob filter.
Let trackers have a random coordinate and uniq id.

1. Find the closest target to tracker.
2. Assign that target id to the trackers uniq id.
3. Set the tracker position at targets position.

The problem with that is that multiple targets can pull the same tracker.
So a tracker needs a taken or not taken flag.
