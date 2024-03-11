
<img width="300" alt="Screen Shot 2024-03-10 at 1 46 05 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/04f961c8-24c5-4b2e-b0ec-36d03e0c4a57">

1. [Getting Started](#installation)
2. [Logging In](#log)
3. [Map and Filters](#map)
4. [Seeing and Leaving Reviews](#reviews)
5. [Personal Profile](#personal)
6. [Reports](#report)

<a name="installation"/>

## Getting Started

### System Requirements
* [Node](https://nodejs.org/en/download)
* [MongoDB](https://www.mongodb.com/docs/manual/installation/)

### Deployment
1. Clone the repository using `git@github.com:JDingle77/UCLAnus.git`
2. Started MongoDB using the command `mongod` inside terminal
3. Create two terminal windows, one inside the folder `/frontend` and the other inside the folder `/backend`
4. In both terminal windows, `npm install` to install the dependencies
5. In both terminal windows, run `npm start` to started the webpage

In order to run the app with GithubSSO, you must create a file at `/backend/githubsso.json` in the following format:
```
{
    "clientID": "placeholder",
    "clientSecret": "placeholder",
    "apiToken" : "placeholder"
}
```

In order to run the app with Google Maps API, you must place your Google API key information in the file at `/frontend/src/Components/mapsapikey.json` in the following format:
```
{
    "mapsApiKey": "placeholder",
    "mapSignature": "placeholder"
}
```

<a name="log"/>

## Logging In

UCLAnus currently uses Github Single Sign On to handle login procedures. On the right hand side of the navigation bar, there should be a button located for you to sign in.
<img width="1712" alt="Screen Shot 2024-03-10 at 1 27 06 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/244a8c7e-c0f5-4670-9145-b11b2e3715b6">

After clicking sign in, you should be brought to the following page. Enter your login information, and accept any requests for access.

<img width="250" alt="Screen Shot 2024-03-10 at 1 33 24 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/9e9686b9-82d3-4b95-a82a-dc98d70b96f0">

To verify that you've been signed in, the sign in button should have changed to this.

<img width="246" alt="Screen Shot 2024-03-10 at 1 46 05 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/44721d70-4e09-40e2-ab8d-ab3f0d966ebe">

<a name="map"/>

## Map + Filter

If you have the MapAPI key added, your map on the homepage should look like the following. The red location icons represent the bathroom, the blue circle icon represents your current location, if you've allowed location services.

<img width="609" alt="Screen Shot 2024-03-10 at 2 12 04 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/c575b708-5c56-40ec-ba3f-ca2293d8fcee">

Hovering over the red icons brings shows you the name of the bathroom, and clicking the icon will bring you to the bathrooms page.

To filter out for certain bathrooms, you can use the filter button on the left hand side to bring up a filter dialog.

<img width="296" alt="Screen Shot 2024-03-10 at 2 15 44 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/63600001-80a9-45a1-b289-31023d34f695">
<img width="296" alt="Screen Shot 2024-03-10 at 2 15 50 PM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/492af8e1-224d-43a8-87e8-3dfb8576b425">

Adjusting the filter dialogs allows you to filter out by distance, rating, and which gender each bathroom has. Also, you can see directly on the bathroom list which genders the bathroom have, some pictures of the bathroom, and about how far the bathroom is from your current distance.

<a name="reviews"/>

## Seeing and Leaving Reviews

To see a bathrooms reviews, click on the arrow in the home bar which will bring you to the main room page <img width="250" alt="Screen Shot 2024-03-11 at 10 31 00 AM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/6127ee6a-061d-4a28-b321-0ddfc5f0c008">

On this page, all the reviews should be visible with the number of stars, username of review, along with a description (if any).

To leave a review, hit the "Write A Review" button
<img width="100" alt="Screen Shot 2024-03-11 at 10 35 12 AM" src="https://github.com/JDingle77/UCLAnus/assets/36338580/f87a8b65-37c9-41b0-9b95-146389772fe7"> which will open up a dialog box to leave a review.

After filling out the review form, hit submit and the window should refresh and show the new review.


<a name="personal"/>

## Personal Profile

<a name="report"/>

## Reports