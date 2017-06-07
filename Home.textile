Welcome to the Location Aware Narratives (LAN) LandscapeAnalysis wiki!

Evaluation of Point of Interests for Location Aware Narratives
The selection of points of interest in a location aware narrative has a substantial effect on the story and the user experience. In order to help minimise the risk of unsuitable locations for the narrative and ensure a pleasant user experience, further analysis on the selection of point of interest must be performed.
Possible data sources:
*Local points of interest
*Listed buildings
*Metadata from location that people show interest e.g. geolocation data from Flickr
*Area safety data
*Time of the day, day in the week, and season in the year (it can be a very different experience accordingly)
*Park and green area locations
*Historical data from people walking around the area
*Crowdsource the suitability of locations
Outcome
Sum of score and compare with authoring locations.
Future Work
Landscape Analysis for Location Aware Narratives
The effect of a route that someone takes during the navigation of a story with location constrains has a very important role on the satisfaction and positive experience of the participant.
The problem:
Authors of location aware stories are usually unaware of the importance of the location of 2 nodes and the possible route that a participant might take can have a profound effect on the participant’s experience. Location aware narrative authors usually take photos of interesting places that want the readers to see, but do not think about the experience of a reader getting to that place; this can have a negative effect on the experience as a whole.
Proposed solution:
There must be some minimum metric that must be satisfied from a location routing perspective that should be satisfied before a story is accepted as meeting the criteria for progressing to the next step. A classification of a route from node A to node B must be calculated and make sure that the route will be satisfactory to the user.
Possible initial study:
Quercia D, et al 2014, completed a study which calculates a route to allow users navigate a short (not necessarily the shortest) and also enjoyable route from A to B. It calculates this route by firstly dividing the area of possible participant waling space in cells, each of which is 200m x 200m in size. Then calculates a numeric value that corresponds to how pleasant a walk in that cell will be by using crowdsourcing and Flickr picture tags analysis. Similarly, in StoryPlaces such a metric can be evaluated to ensure a story will meet certain thresholds, some feedback can be given to the author to correct possible issues.
Possible data sources:
Local points of interest
Listed buildings
Park locations
Metadata from locations that people get a lot of photos e.g. geolocation data from Flickr
Historical data from people walking around the area
Urban area safety data
Time of the day, day in the week, and season in the year (it can be a very different experience accordingly)

References
Daniele Quercia, Rossano Schifanella, and Luca Maria Aiello. 2014. The shortest path to happiness: recommending beautiful, quiet, and happy routes in the city. In Proceedings of the 25th ACM conference on Hypertext and social media (HT '14). ACM, New York, NY, USA, 116-125. 
