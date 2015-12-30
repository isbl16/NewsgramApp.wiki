### Newsgram is an app that focuses on community news. Inspired by the app Instagram, it combines an interactive map feature with geo-tagged photos and videos with short captions, and uses interactive community-building design elements, such as commenting, liking, and adding other users as friends on the app, to create sentiment and personal attachment.
***
# Usage
Newsgram uses the Ionic framework for its portability on both iOS and Android mobile devices. 

## To preview on a desktop/laptop:
1. Install [ionic](http://ionicframework.com/getting-started/) (step 1)
2. Clone this repository
3. In a terminal: 
`$ cd NewsgramApp`
`$ ionic serve -l`

## To preview on a mobile device:
1. Install [ionic View](http://view.ionic.io/) on your mobile device
2. Create an ionic account when prompted
3. Click on 'Preview an app' from the right drop down menu
4. Enter the app id: 50537520 and load the app

#Features
The app is designed and developed to be a prototype only, for the purpose of demonstrating how technology can be used to solve a journalistic issue. The main features that were implemented:
## Newsfeed
* A newsfeed of posts (extracting data from a JSON file) that can be sorted by either popularity or date
* Clicking an image to reveal more details about the post
* Clicking on a map icon in a post to bring up it's location on the map
## Map
* Centers around the suburb of St Lucia and reveals pins indicating where images were taken
* Search box filters through posts where location/description/name matches search term, and displays pins accordingly
## Camera
* Activates the phone's camera  

Other features were only partially implemented for the purpose of simulation.
