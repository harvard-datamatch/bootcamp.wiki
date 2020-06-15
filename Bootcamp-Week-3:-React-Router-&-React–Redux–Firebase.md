# This page is still under construction; please hold off on starting the material until it's finalized :)

This week, we will be working on expanding our basic React application to allow for multiple pages and connecting Firebase and React together. As usual, if you're stumped, try to come out to one of my office hours to ask questions! Let's get into this week's material.

## Video

Again, the videos are split up as follows (they are also linked in their respective sections below):

* Video 1 link
* Video 2 link

You can find the slides here: [Slides]()

Below is a "transcript" of the major steps of the coding, so you can easily come to this document to reference commands that you might have missed. It is not a replacement for the video itself because I explain more in detail conceptual aspects of what each command does. The "transcript" is to supplement the video and not the other way around!

## React Router

Link to Video on React Router: [Video]()

The easiest way to add multiple pages to your React application is to use a router; a router takes in requests from the user (the specific path/link the user wants) and dynamically renders the correct page (read React component) for the user.

1. Install React Router: `npm install --save react-router-dom`

1. Then in your `index.js` file, import the Router at the top:

    ```js
    import { BrowserRouter } from "react-router-dom";
    ```

1. Then wrap your App component with the BrowserRouter:

    ```js
    <BrowserRouter>
      <App />
    </BrowserRouter>
    ```

1. Follow the video to change the CardEditor and CardViewer components to be rendered on different routes/URL paths.

    * If you weren't able to catch some of my code, here are the changes I've made so far: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/6d01f92491f2193a095ce4c263174f39f1b0fe7d). You'll want to at the green highlighted changes, the code that I added.

### TASK #1: Homepage

Blah blah written homepage task

## Setting up Firebase

Link to Video on React/Firebase (and Redux) connection: [Video]()

There is some setup necessary to connect Firebase to our React Application. (We only set up Firebase hosting last week, so this week is actually connecting Firebase to React.)

### Resources

Docs on React Router: https://reacttraining.com/react-router/web/guides/quick-start

### TASK #2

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

    * If you weren't able to catch some of my code, you can find my changes for this part here: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/6f07bc79da762d1b7c65f39d6a712ac998dd2b05). You'll want to look at the green highlighted changes, the code I added.

## Connecting Firebase and React with React-Redux-Firebase package

The `react-redux-firebase` package is a wrapper around how we communicate with Firebase, whether it’s the database, authentication, etc. It **abstracts** away a lot of the nasty stuff and leaves us with simple functions that we can call to interact with Firebase.

Moreover, what is Redux? In simple terms, you can think of it as a global state manager. Each component has its own individual state, but with Redux, you can keep a global state with which each component has access to. When we take data from Firebase, we store it locally in our app and Redux is where we store it; that's why Redux is called a global **STORE**. We don't really need to know how Redux works, since again a lot of it is abstracted away for us.

### TASK #3

1. Install the following packages: `npm install --save redux react-redux react-redux-firebase`

1. Install the Redux DevTools Extension (optional, but super helpful!!!). I use it a lot to explain things, but it's just a really nice way to visualize everything. http://extension.remotedev.io/#installation

1. Follow the video to initialize React-Redux-Firebase and connect to React app. I use the [Getting Started](https://react-redux-firebase.com/docs/getting_started.html) section from the React-Redux-Firebase docs as a guide to this part.

    * If you weren't able to catch some of my code, you can find my changes for this part here: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/472745657a2e8587d86e735d72384b181121566b). You'll want to look at the green highlighted changes, the code I added.

### Resources

Want to learn more about Redux? https://redux.js.org/introduction/getting-started

## Once you're done

Fill out this [form]() when you're done! Make sure to deploy your app, so I can take a look. It'll notify me to review your work and let me know you finished.

Form link: **Insert form link**
