# This page is still under construction and is subject to change!

**Soft deadline: July 1st**

This week, we will be retrieving and saving our flashcards data into Firebase Realtime Database. This allows us to have many different decks of flashcards and allow you to access saved flashcards that other people have created. This is a super exciting week to bring lots of what we've learned together, and it's a good amount of material, so try to start early! As usual, if you're stumped, try to come out to one of my office hours to ask questions.

## Video

I've split up the videos into as reasonable as possible parts and tried to keep them concise, but there's just a lot of material and so there are longer videos this week. Videos are also linked below in their respective sections.

* Higher-order Components Introduction
  * [withRouter]()
  * [connect]()
  * [firebaseConnect]()

* [CardViewer component]()

* [CardEditor component]()

* [Homepage]()

You can find the slides here: [Slides](https://docs.google.com/presentation/d/15ZMKr4Cvuy8w7yDKhyQiv6FsaqImVyDJprVHHWif6hc/edit#slide=id.g85456df69b_0_457)

## Week 3 Solution

I will post the solution videos later, but here's the source code:
* This is what my Firebase Realtime Database looked like: [JSON](https://pastebin.com/RqaAQ8Td)
* Video explaining how to actually manually add data to Firebase Realtime Database coming soon...
* [Homepage code](https://github.com/harvard-datamatch/bootcamp/commit/fd107bb4b2ef521b1f91285199dece40b94d8724)
* If you want to browse all of week 3 files: [link](https://github.com/harvard-datamatch/bootcamp/tree/week3-solution)

## Higher-order Components

Now that we have Firebase Realtime Database and a Redux store, our components need ways to interact with these things. This is where **higher-order components** come into play. Higher-order components are functions that take as input React components and return enhanced, more powerful React components (by passing in more props). There are three higher-order components that we will use: `withRouter`, `connect`, and `firebaseConnect`.

### withRouter(Component)

Link to Video on `withRouter`: [Video]()

`withRouter` gives a component access to the following aspects of the React Router through props:
* `history` allows the component to mutate browser history
* `location` tells the component the pathname (URL) the component is rendered on
* `match` object gives information on how the path specified in the Route component matched the path URL

The `match` object allows us to create Route parameters, dynamic values that are set in a page's URL. For example, if we want a Route component to match all URL paths of type `/test/:id` and we go to the URL `/test/asdf`, then we can access the Route/URL parameter `asdf` by going to `props.match.params.id`. If you want to learn more about Route parameters: https://medium.com/better-programming/how-to-pass-multiple-route-parameters-in-a-react-url-path-4b919de0abbe

Small exercise: create a Route that matches the URL `/users/joshua`, where I can get the parameter `joshua` from the `match` object prop, specifically `props.match.params.name` should equal `joshua` if I got to the URL `/users/joshua`.

Documentation on `withRouter`: https://reacttraining.com/react-router/core/api/withRouter

### connect(mapStateToProps)(Component)

Link to Video on `connect`: [Video]()

`connect` connects a React component with the Redux store allowing the React component to retrieve data from the Redux store. (The React component can also mutate the Redux store through the `dispatch` prop, but we will not be covering this.) The main part of the `connect` higher-order component is the `mapStateToProps` function that is the first parameter into `connect`.

`mapStateToProps` is a function that takes state (that is Redux global state), picks and chooses what part of the Redux state it wants, and returns an object that is passed as a prop into the Component. So, the following simple `mapStateToProps` function will pass the prop `test` (which has value `'1234'`) and the prop `isEmpty` (which is the value of `firebase.profile.isEmpty` in the Redux state) into the Component, which we are trying to enhance.

```js
const mapStateToProps = state => {
  const isEmpty = state.firebase.profile.isEmpty;
  return { test: '1234', isEmpty: isEmpty };
}

export default connect(mapStateToProps)(Component);
```

Documentation on `connect`: https://react-redux.js.org/api/connect

### firebaseConnect([])(Component)

Link to Video on `firebaseConnect`: [Video]()

`firebaseConnect` requests data from Firebase Realtime Database to be stored in the Redux global store and provides the enhanced component with Firebase props (like `login`, `logout`, `createUser`, `update`, etc). You'll see `firebaseConnect` used in conjunction with `connect` a lot because once we have data from Firebase Realtime Database in the Redux global store, we would usually like the React component to get the data from the Redux global store.

The first parameter to `firebaseConnect` is an array, which are all the database paths at which you want to retrieve data from in Firebase Realtime Database. Remember that the time it takes to retrieve data is unknown, so data will often be undefined to start with in Redux, until the data is loaded into Firebase. Moreover, in the render function, make sure to use the `isLoaded` function to have the React component wait for the data to be loaded into Redux.

Small exercise: Instead of retrieving all of `/flashcards`, try solely retrieving one of your deck's name only. (Hint: you'll have to use a deeper query, like `/flashcards/something/something`, where you fill in the something.) Then, display that name once again in your Test component using the `connect` higher-order component to pass the name as a prop into the React component.

Resources
* Another explanation of `firebaseConnect`: https://react-redux-firebase.com/docs/queries.html#firebaseConnect
* `firebaseConnect` documentation: https://react-redux-firebase.com/docs/api/firebaseConnect.html
* Documentation on `isLoaded`: https://react-redux-firebase.com/docs/api/helpers.html#isloaded