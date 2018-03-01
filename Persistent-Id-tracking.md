A blob filter does not give a id to a blob, only coordinate.
To be able to compare history and now, a persistent id attached to a blob is required.

Let targets have the coordinates from the blob filter.
Let trackers have a random coordinate and uniq id.

1. Find the closest target to tracker.
2. Assign that target id to the trackers uniq id.
3. Set the tracker position at targets position.

The problem with that is that multiple targets can pull the same tracker.
So a tracker needs a taken or not taken flag.

```c++
void Persistent_Tracker 
(
	std::vector<cv::KeyPoint>& Targets,
	std::vector<cv::KeyPoint>& Trackers,
	float Proximity = 10.0f,
	int Persistence = 100
)
{
	for (size_t I = 0; I < Targets.size (); I = I + 1)
	{
		float Distance_Min = 10000;
		float Distance;
		ssize_t Index_Min = -1;
		
		//Find the closest tracker to the target and
		//exchange information.
		for (size_t J = 0; J < Trackers.size (); J = J + 1)
		{
			Distance = cv::norm (Trackers [J].pt - Targets [I].pt);
			
			//It is very important to update used trackers also.
			//If the tracker is being used then only track the target in proximity.
			if ((Trackers [J].octave > 0) && (Distance > Proximity)) {continue;};
			
			//The tracker is not used or
			//The tracker is used and within proximity.
			if (Distance < Distance_Min)
			{
				Distance_Min = Distance;
				Index_Min = J;
			}
		}
		if (Index_Min == -1) {continue;};
		
		//Exchange information.
		Targets [I].class_id = Trackers [Index_Min].class_id;
		Trackers [Index_Min].pt = Targets [I].pt;
		
		//Set the tracker tolerance (octave)
		Trackers [Index_Min].octave = Persistence;
	}


	//Tracker that does not track will lose interest and 
	//release it self to tracke other targets.
	for (size_t I = 0; I < Trackers.size (); I = I + 1)
	{
		if (Trackers [I].octave > 0) 
		{
			Trackers [I].octave -= 1;
		};
	}
}

```
