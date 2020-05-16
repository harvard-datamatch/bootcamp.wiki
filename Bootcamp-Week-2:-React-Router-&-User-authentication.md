This week, we will be working on expanding our basic React application to allow for multiple pages and implementing basic user authentication (user sign-up, login, confirming email, etc.). As usual, if you're stumped, try to come out to one of my office hours to ask questions! Let's get into this week's material.

## Video

You can find the video link for this week here: **Insert link**

You can find the slides here: **Insert link**

Below is a "transcript" of the major steps of the coding, so you can easily come to this document to reference commands that you might have missed. It is not a replacement for the video itself because I explain more in detail conceptual aspects of what each command does. The "transcript" is to supplement the video and not the other way around!

## React Router

The easiest way to add multiple pages to your React application is to use a router; a router takes in requests from the user (the specific path/link the user wants) and dynamically renders the correct page (read React component) for the user.

### TASK #1

1. Install React Router: `npm install --save react-router-dom`

1. Then in your `index.js` file, import the Router at the top:

    ```js
    import { BrowserRouter as Router } from "react-router-dom";
    ```

1. Then wrap your App component with the Router:

    ```js
    <Router>
      <App />
    </Router>
    ```

1. Follow the video to create routes to the Main page, Register page, and App page (and the actual pages themselves).

    * If you weren't able to catch some of my code, here are the changes I've made so far: [link](https://github.com/harvard-datamatch/bootcamp/commit/6e375f1db7f49ba516245b80331b9ae133c0bebc). You'll want to look on the right side for my changes.

1. Write some CSS! Spice up your page however you want.

## Setting up Firebase and React-Redux-Firebase

Once again, Firebase proves worthy, so we will be using Firebase for our user authentication! There is some setup necessary to connect Firebase to our React Application and to turn on Firebase user authentication.

1. Install Firebase for our React app: `npm install --save firebase`

1. Go to Firebase to register your app. Then copy the config to your `index.js` file.

    ```js
    import firebase from "firebase/app";

    const firebaseConfig = {
      apiKey: "some_api_key",
      authDomain: "blah.firebaseapp.com",
      ...
    };

    firebase.initializeApp(firebaseConfig);
    ```
