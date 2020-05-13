With every coding project, there requires a bit of setup needed to make sure your development environment is up to date and you have the needed requirements to develop and run code successfully. This is why week 1 may seem the most boring week of bootcamp (yet super important!), so let's get right into it.

## Video

You can find the video link for this week here: **Insert link**

## Learning React

The first step to this whole bootcamp is **learning React**. Javascript is almost solely the only thing you will be using to write code for this project as the framework to build our whole application is React. Yes, you should know at least a little bit of Javascript prior to this (CS50 level is sufficient)!

The BEST way to introduce React is with Facebook's own tutorial: [https://reactjs.org/tutorial/tutorial.html](https://reactjs.org/tutorial/tutorial.html).

Yes, it may seem a lot, but it is **worth it** every bit. This will be the majority of the work for this week.

### TASK #1

***

Do the React [tutorial](https://reactjs.org/tutorial/tutorial.html). You should use **Setup Option 2**, where you set up your own local development environment. Don't just read the tutorial, do it!

## Setting up Firebase

React is the framework we use to build the Datamatch website. To store user data, we use Firebase, essentially a database (but, Firebase is much more) that our React app will talk to directly. Over the next weeks, we'll see how useful Firebase is and how it supports much of our needs. Let us set it up:

### TASK #2

***

1. Create a Firebase account via https://firebase.google.com/. Link your college email or personal, whatever you prefer.

2. Go to your console: https://console.firebase.google.com/. We're gonna create a new project! Name your project whatever you want, I went with `bootcamp`.

3. We don't need Google Analytics, and violà, you've successfully created your Firebase project!

## Setting up your development environment

Since you did the React tutorial, you should have `node` and `npm` installed. If you don't... go do that React tutorial!! Here are the versions of the tools I'm working with:

```
node: v10.16.3
npm: 6.9.0
firebase-tools: 8.1.1
```

(I'm pretty sure the versions don't really matter for right now, but if something breaks, it's most likely a version issue, so stop by my office hours to debug it!)

### TASK #3

***

https://medium.com/swlh/how-to-deploy-a-react-app-with-firebase-hosting-98063c5bf425

Adding `"predeploy": "npm run build"`

## Once you're done

Fill out this form when you're done! It'll notify me to review your work and let me know you finished.