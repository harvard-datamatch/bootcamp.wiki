**Soft deadline: June 22nd**

This week, we will be working on expanding our basic React application to allow for multiple pages and connecting Firebase and React together. This week is a lighter coding workload than usual as it's a lot more of introducing new concepts than actually coding. As usual, if you're stumped, try to come out to one of my office hours to ask questions! Let's get into this week's material.

## Video

Again, the videos are split up as follows (they are also linked in their respective sections below):

* [React Router](https://harvard.zoom.us/rec/share/_ZwpBr3uqElIBZ3o9HCFX7czJKvoT6a81ShPqfYImRvGGYi_H_9d_5qekzbE0Fal?startTime=1592089867000)
* [Intro to Firebase Realtime Database](https://harvard.zoom.us/rec/play/7pYscrqrrTM3TNaQsgSDV6UvW9W0e6msgCgZ-fQKzEawBiUAYFWkYLYSZuPDQm5Gu6I822gzO9yMDE_2?autoplay=true&startTime=1592707427000)
* [React-Redux-Firebase](https://harvard.zoom.us/rec/share/6uFpKIjy7WxJEpHutmDnVqQdJYHuX6a81CdNr6ZbzEx_oZgL2spvgf-DsPZY-snr?startTime=1592171607000)

You can find the slides here: [Slides](https://docs.google.com/presentation/d/1rl0k_TTZVtRT2na2vG7wVnIy2ntcSQ9eKZM6giQJ9oU/edit?usp=sharing)

Below is a "transcript" of the major steps of the coding, so you can easily come to this document to reference commands that you might have missed. It is not a replacement for the video itself because I explain more in detail conceptual aspects of what each command does. The "transcript" is to supplement the video and not the other way around!

## Week 2 Solution

After each week's material, I will try to post a video explaining the solutions to the required tasks. For right now, here's the solution code:
* [Video link](https://harvard.zoom.us/rec/share/x8F_aIjw-HpIGYHMtlzwfu0aPoPBeaa8gHRPr6AKyh734Wf3uQ2ACxo95kLCwDtI?startTime=1592543405000) for explanation of required parts
* Changes I made [code diff](https://github.com/harvard-datamatch/bootcamp/commit/a6a65a3d2c997b79b2a427e1a84b83dad3580518)
* If you want to browse [CardViewer.js](https://github.com/harvard-datamatch/bootcamp/blob/week2-solution/src/CardViewer.js) and [all files](https://github.com/harvard-datamatch/bootcamp/tree/week2-solution/)
* Additional/Optional tasks: [code diff](https://github.com/harvard-datamatch/bootcamp/commit/dcc5dee6db4ca81b347f63cafc6d3df5be0a0fa8) and [all files](https://github.com/harvard-datamatch/bootcamp/tree/week2-extras)

## React Router

Link to Video on React Router: [Video](https://harvard.zoom.us/rec/share/_ZwpBr3uqElIBZ3o9HCFX7czJKvoT6a81ShPqfYImRvGGYi_H_9d_5qekzbE0Fal?startTime=1592089867000)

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

    * If you weren't able to catch some of my code, here are the changes I've made so far: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/fbcce89a5d30d71cb684605d3335fc4d45be6aff). You'll want to at the green highlighted changes, the code that I added.

### TASK #1: Homepage

You are going to implement a Homepage component to be the `/` route/path for our application. A brief outline in words what needs to be done:

1. Create a new file `Homepage.js`, create a `Homepage` component, and export it, just like how we did it with the other components before. Decide if we should use a functional or class component (it doesn't really matter).

1. Add two links to be rendered, one linking to `/viewer` and the other linking to `/editor`.

1. Finally, add the `/` route to `App.js` and make it render the `Homepage` component, imported from `Homepage.js`.

Come out to my office hours, if this still doesn't make sense, or email/Slack me with questions!

### Resources

Docs on React Router: https://reacttraining.com/react-router/web/guides/quick-start

## Intro to Firebase Realtime Database

Link to Video on Firebase Realtime Database: [Video](https://harvard.zoom.us/rec/play/7pYscrqrrTM3TNaQsgSDV6UvW9W0e6msgCgZ-fQKzEawBiUAYFWkYLYSZuPDQm5Gu6I822gzO9yMDE_2?autoplay=true&startTime=1592707427000)

Link to slides: [Slides](https://docs.google.com/presentation/d/1mf_uNlE_GQ1bXQ9Ff_6b-Vr9mR0s9Cv3Mw_OZWH1uN4/edit?usp=sharing)

We need a way to save flashcard data permanently and persistently in a database. We will be using Firebase Realtime Database to do this! In short, Firebase Realtime Database is just a huge Javascript dictionary/object with strings, integers, and booleans as keys and values (called a JSON format).

### TASK: Add flashcards to database

Create 2 decks of flashcards, each deck with a `name` and `cards` attribute. The `name` attribute will be a string and the `cards` attribute will be a list/array of 3 cards in your Firebase Realtime Database. *(I know I mentioned 5 cards per deck in the video, but feel free to do only 3.)* Each card should be an object that has a `front` and `back` attribute (just like the internal state in our `App` component). All your sets of flashcards should go under the same `flashcards` (or similarly named) path. You will also need to come up with a key for both of your flashcards decks (can be as simple as `deck1` and `deck2`). Export your database as a JSON and submit to this [form](https://forms.gle/BJHt6XEYibqsV87J8).

* A small hint (do try out the task on your own first!): https://pastebin.com/CUiWLYfj

**Note: this task has its own submission form: https://forms.gle/BJHt6XEYibqsV87J8**

### Resources

More on structuring your Firebase data: https://firebase.google.com/docs/database/web/structure-data

## Setting up Firebase

Link to Video on React/Firebase (and Redux) connection: [Video](https://harvard.zoom.us/rec/share/6uFpKIjy7WxJEpHutmDnVqQdJYHuX6a81CdNr6ZbzEx_oZgL2spvgf-DsPZY-snr?startTime=1592171607000)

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

    * If you weren't able to catch some of my code, you can find my changes for this part here: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/83c32492e5050d6aece045b47d4ed3119b87f56b). You'll want to look at the green highlighted changes, the code I added.

## Connecting Firebase and React with React-Redux-Firebase package

The `react-redux-firebase` package is a wrapper around how we communicate with Firebase, whether it’s the database, authentication, etc. It **abstracts** away a lot of the nasty stuff and leaves us with simple functions that we can call to interact with Firebase.

Moreover, what is Redux? In simple terms, you can think of it as a global state manager. Each component has its own individual state, but with Redux, you can keep a global state with which each component has access to. When we take data from Firebase, we store it locally in our app and Redux is where we store it; that's why Redux is called a global **STORE**. We don't really need to know how Redux works, since again a lot of it is abstracted away for us.

### TASK #3

1. Install the following packages: `npm install --save redux react-redux react-redux-firebase`

1. Install the Redux DevTools Extension (optional, but super helpful!!!). I use it a lot to explain things, but it's just a really nice way to visualize everything. http://extension.remotedev.io/#installation

1. Follow the video to initialize React-Redux-Firebase and connect to React app. I use the [Getting Started](https://react-redux-firebase.com/docs/getting_started.html) section from the React-Redux-Firebase docs as a guide to this part.

    * If you weren't able to catch some of my code, you can find my changes for this part here: [Github link](https://github.com/harvard-datamatch/bootcamp/commit/fa9557ae42616a76a8c348a8366920e1205c3ee3). You'll want to look at the green highlighted changes, the code I added.

### Resources

Want to learn more about Redux? https://redux.js.org/introduction/getting-started

## Once you're done

(Make sure to fill out the Intro to Firebase Realtime Database form separately!!!!)

Fill out this [form](https://forms.gle/SgYMy3gGYhGyrZM78) when you're done! Make sure to deploy your app, so I can take a look. It'll notify me to review your work and let me know you finished.

Form link: https://forms.gle/SgYMy3gGYhGyrZM78
