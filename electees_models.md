# electees/models.py

Contains the model classes associated with the electeesmodule
## Utility functions
`electee_stopped_electing`: For a given electee profile, updates the necessary bits to have them removed from the electing process. Removes them from electee groups/teams, unsigns them up from future events, and doesn't list them with the electees anymore. The profile is retained in case they change their mind in the future, however.

`add_group_threshold_pts`: For the group/team, goes through all current, completed service and social events and tabulates if enough of the group was present to earn points in the electee competition.

## ElecteeGroup
An electee group/team. Links together the leaders, members, and other attributes.
### Custom methods:
`unicode`: Basically the print method. Gives group name and term  
`get_current_leaders`: A class method which gets all of the leaders for the groups for the current term  
`add_threshold_attendance_points`: Wrapper that calls `add_group_threshold_pts` for the given team.  
`sum_group_points`: Tallies up the group points from group events and saves the value into the point field.  
`get_points`: Adds up points and returns the value  
`get_ranking`: Determines the number of teams with more points than this one to get the team's ranking

### Fields:
**group_name**: The team's name  
**leaders**: M2M for the leader profiles  
**officers**: M2M for officer liaison profiles  
**members**: M2M for member profiles  
**points**: The number of points the team has (as of last tabulation)  
**term**: The `AcademicTerm` in which the team was active


**TODO**: Continue here