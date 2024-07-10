This guide aims to cover the essential steps of how to develop a 6G Sandbox component taking the `.dummy_component` as a reference.

# How a component is deployed
The first step is to understand how the basic workflow of a Trial Network deployment works:

![image](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuV9ApSlEp2jMiD5L2F7pSVPLi59mIIt8oQzKSCxFBSZFIyqhKJ1KqCZCAoWjATQ4AzUrWoj7g3DIyFTMS4xCoKbAJCvMqCWlBO5f8co74OLswEdfSJcavgK0_GG0)

When a TN descriptor is registered in the TNLCM, it will make a succession of requests to Jenkins, to start the deployment of each component one at a time.
Each request contains a preset of jenkins parameters (as listed 