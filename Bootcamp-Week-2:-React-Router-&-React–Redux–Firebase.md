This week, we will be working on expanding our basic React application to allow for multiple pages and connecting Firebase and React together. As usual, if you're stumped, try to come out to one of my office hours to ask questions! Let's get into this week's material.

## Video

I've split up the video into many parts, so it is manageable to watch and go through. It may feel like a lot more material this week, but it's because last week's material was majority the React tutorial. This week and in the future, there'll be much more of me "lecturing" and live programming as there aren't as structured tutorials/curriculum around these topics.

There are two videos this week: [React Router](https://harvard.zoom.us/rec/share/4pNpIL_Q5mZJfrPA-EHOWr88BrTlaaa80CNIq_EKzflIVI2RDtYFQzVj3HzMTjg?startTime=1589680060000) and [React-Redux-Firebase](https://harvard.zoom.us/rec/share/ovx-KIjX6HxOSI3B53HzcYwbG621X6a82nIcqPEMmk2Cl8-bvo2ihJQ866c3eAC2?startTime=1589756246000)

You can find the slides here: [Slides](https://docs.google.com/presentation/d/1rl0k_TTZVtRT2na2vG7wVnIy2ntcSQ9eKZM6giQJ9oU/edit?usp=sharing)

Below is a "transcript" of the major steps of the coding, so you can easily come to this document to reference commands that you might have missed. It is not a replacement for the video itself because I explain more in detail conceptual aspects of what each command does. The "transcript" is to supplement the video and not the other way around!

## React Router

Link to Video on React Router: [Video](https://harvard.zoom.us/rec/share/4pNpIL_Q5mZJfrPA-EHOWr88BrTlaaa80CNIq_EKzflIVI2RDtYFQzVj3HzMTjg?startTime=1589680060000)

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

    * If you weren't able to catch some of my code, here are the changes I've made so far: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/6e375f1db7f49ba516245b80331b9ae133c0bebc). You'll want to at the green highlighted changes, the code that I added.

1. Write some CSS! Spice up your page however you want.

## Setting up Firebase

Link to Video on React/Firebase (and Redux) connection: [Video](https://harvard.zoom.us/rec/share/ovx-KIjX6HxOSI3B53HzcYwbG621X6a82nIcqPEMmk2Cl8-bvo2ihJQ866c3eAC2?startTime=1589756246000)

There is some setup necessary to connect Firebase to our React Application. (We only set up Firebase hosting last week, so this week is actually connecting Firebase to React.)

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

## Connecting Firebase and React with React-Redux-Firebase package

The `react-redux-firebase` package is a wrapper around how we communicate with Firebase, whether its the database, authentication, etc. It **abstracts** away a lot of the nasty stuff and leaves us with simple functions that we can call to interact with Firebase.

Moreover, what is Redux? In simple terms, you can think of it as a global state manager. Each component has its own individual state, but with Redux, you can keep a global state with which each component has access to. When we take data from Firebase, we store it locally in our app and Redux is where we store it; that's why Redux is called a global **STORE**. We don't really need to know how Redux works, since again a lot of it is abstracted away for us.

### TASK #3

1. Install the following packages: `npm install --save redux react-redux react-redux-firebase`

1. Install the Redux DevTools Extension (optional, but super helpful!!!). I use it a lot to explain things, but it's just a really nice way to visualize everything. http://extension.remotedev.io/#installation

1. Follow the video to initialize React-Redux-Firebase and connect to React app. I use the [Getting Started](https://react-redux-firebase.com/docs/getting_started.html) section from the React-Redux-Firebase docs as a guide to this part.

    * If you weren't able to catch some of my code, you can find my changes for this part here: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/387ec5b9541c47998acb78045f90b923c20385e8). You'll want to look at the green highlighted changes, the code I added.

## User Authentication

Originally, I was going to cover user authentication this week, but it seemed better fitting for a later time! Stay tuned.

## Once you're done

Fill out this [form](https://forms.gle/NnozWxY5ET6QD4CC9) when you're done! Make sure to deploy your app, so I can take a look. It'll notify me to review your work and let me know you finished.

Form link: https://forms.gle/NnozWxY5ET6QD4CC9

## Resources

Docs on React Router: https://reacttraining.com/react-router/web/guides/quick-start

Want to learn more about Redux? https://redux.js.org/introduction/getting-started