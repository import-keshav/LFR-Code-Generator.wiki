## Node generator
This module marks nodes or says points where BOT have to take decisions on the image of the track.
This module may receive different types of track images, but at the end, it returns an image with nodes (marked on the image), where these nodes are the final decided nodes.

## Backend Graph Generator
This module generates a directed graph in the backend. A graph where the shortest path is computed with the help of an algorithm.

## Outline Shortest Path On Image
This module outlines the shortest path of the track on the image.
It receives the image and outlines the shortest path of the track and returns image which will be displayed to the user.

## Generate code for the shortest path
This module returns code for the BOT from the shortest path.

## Marker Module
This module is used for marking things on the image.
### Uses :
1. To mark the starting and ending points of the track.
2. It’s used by the node generator module to mark nodes on the image.
3. Used by Outline shortest path image module for outlining track.
