A blob filter does not give a id to a blob, only coordinate.
To be able to compare history and now, a persistent id attached to a blob is required.

Let targets have the coordinates from the blob filter.
Let trackers have a random coordinate and uniq id.

1. Find the closest target to tracker.
2. Assign that target id to the trackers uniq id.
3. Set the tracker position at targets position.

The problem with that is that multiple targets can pull the same tracker.
So a tracker needs a taken or not taken flag. In this case the variable `Persistence` is saying taken when `Persistence > 0` and not taken when `Persistence = 0`.

```c++

struct CM_Tracker
{
	cv::Point2f P;
	cv::Point2f D;
	int Duration;
	int Persistence;
	int Id;
};

void Persistent_Tracker 
(
	std::vector<cv::KeyPoint>& Targets,
	std::vector<CM_Tracker>& Trackers,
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
			Distance = cv::norm (Trackers [J].P - Targets [I].pt);
			
			//It is very important to update used trackers also.
			//If the tracker is being used then only track the target in proximity.
			if ((Trackers [J].Persistence > 0) && (Distance > Proximity)) {continue;};
			if (Distance < Distance_Min)
			{
				Distance_Min = Distance;
				Index_Min = J;
			}
		}
		if (Index_Min == -1) {continue;};
		
		Trackers [Index_Min].D = Trackers [Index_Min].P - Targets [I].pt;
		Trackers [Index_Min].P = Targets [I].pt;
		Trackers [Index_Min].Persistence = Persistence;
		Trackers [Index_Min].Duration += 1;
	}


	//Tracker that does not track will lose interest and 
	//release it self to tracke other targets.
	for (size_t I = 0; I < Trackers.size (); I = I + 1)
	{
		if (Trackers [I].Persistence > 0) {Trackers [I].Persistence -= 1;};
	}
}

```
