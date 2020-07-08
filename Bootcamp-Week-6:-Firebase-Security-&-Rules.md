# New material to come!

This week we’ll be covering security: how to protect your application’s data and to think thoroughly about who has access to your user's data. Security may not seem like the most interesting topic, but it’s super imperative to consider and understand.

## Video

Again, the videos are split up as follows (they are also linked in their respective sections below):

* [Firebase Security Rules](): How to protect your Firebase Realtime Database with Security Rules
* [Intro to Firebase Cloud Functions](): Covers cloud functions in the context of security conceptually and how to set them up in our application.
* [Firebase Cloud Functions](): Write our first cloud function to get homepage data and call it from our React application

You can find the slides here: [Slides](https://docs.google.com/presentation/d/17OQNkSMR7uQ0NJYxDFqmcATUxQb4ket3CGCKGSsrSPQ/edit?usp=sharing)

## Week 5 Solution

* **Video and solutions will be posted after week 5's soft deadline**
* This is the [code diff]() that I made
* You can access the rest of the files for that week's solution [here]()

## Firebase Security Rules

Link to [Video]()

Firebase Security rules stand between clients (like our application or someone malicious) and the database and make sure the clients are only reading and writing data that they have access to. Rules are written in JSON format, the same as your database structure:

```json
{
  "rules": {
    "flashcards": {
      ".read": true,
      ".write": false,
    },
    "users": {
      "$uid": {
        ".read": "auth.uid == $uid",
        ".write": "auth.uid == $uid",
      }
    },
  }
}
```

Important things mentioned in the video:

**Rule Cascading**: if you allow/disallow read/write permissions at a certain path, then it allows/disallows reads at that certain path and **ALL** children paths. This means that you should try to allow/disallow permissions at the most finest-grain (deepest) path.

**User-based assertions**: the keyword is `auth` and you'll probably be using `auth.uid` only. This gives the authentication data of the current user.

**Wildcard matching**: in the example shown above, the dollar sign `$uid` denotes a wildcard. The specific wildcard above matches all database paths of the form `/users/$uid`, so `$uid = "asdf1234"` if the database path is `/users/asdf1234`. We can use the wildcard value in our assertions, like `"auth.uid == $uid"`, so this assertion/condition relies on the value of the wildcard `$uid` (the specific database path the user is trying to access). The rule above allows read/write permissions to `/users/$uid` if the current user has the same user ID as `$uid`.

**Content-based assertions**: the keywords are `data` (existing data already in the database) and `newData` (only applies to writes, but is the data that is about to be written).

### Resources

* More in depth introduction to Firebase Security rules: https://firebase.google.com/docs/database/security/securing-data
* Full Security Rules Reference: https://firebase.google.com/docs/reference/security/database

### TASK #1

Here are some security rules to implement yourself:

1. `/flashcards/$deckId` write permission: Users can only write to a flashcards deck if either the existing data has an `owner` attribute with value equal to the current user's uid OR there was no existing data and the new data being written has the `owner` attribute value equal to the current user's uid.
    * Thought exercise: why do we need to have 2 cases, where the data already exists or the data doesn't exist?

1. `/homepage/$deckId` write permission: should be the same as the flashcards write permission above.

1. `/users/$uid` write permission: users should only be able to write to their own profile.

### Additional (optional) Tasks

(Easy) Using a `".validate"` rule, make sure that new flashcard decks that are being added have the `cards`, `owner` and `visibility` attributes.
* (Medium) Make sure that the value of the `visibility` attribute is `true/false` or `private/public` or whatever the binary is there. Also make sure that the value of the `owner` attribute is an existing user.

## Intro to Firebase Cloud Functions + Set-up

Link to [Video]()

In the context of security, Firebase Cloud Functions are functions that run Javascript code in isolated servers and have full access to our Firebase Realtime Database. If security rules are too difficult to write (or impossible to), cloud functions provide the necessary data protection and security needed to keep sensitive data out of the reach of malicious hands and only present cleaned, sanitized data.

### Cloud Functions Set-up

1. In your terminal, run `firebase init`.

1. Choose `Functions` by using the arrows and space to select.

1. Then, to answer the questions: choose `Javascript`, `No` to ESlint, and finally `Yes` to install dependencies with npm.

You'll know if you successfully initialized cloud functions if you have a `functions` folder and inside the `functions` folder, you have a `index.js` file.

I didn't touch upon this in the video, but **if Cloud Functions are so isolated and protective of our data, why do we even use Security Rules in the first place?** One of the cons of using cloud functions is their performance (in terms of speed)–you have to send a request to the cloud function, the cloud function has to talk with the Realtime Database, etc. there are a lot of network requests and so calling cloud functions tend to take longer than just asking for data in the Realtime Database. Cloud Functions also cost money, based on the number of function invocations, whereas Security Rules are free and most of the time can do the same job (at a much less performance cost).

## Firebase Cloud Functions

Link to [Video]()

Important points mentioned in the video:

**Creating a cloud function**: The following is a simple cloud function

```js
exports.helloWorld = functions.https.onCall((data, context) => {
  return { hello: 'world' };
});
```

The name of our cloud function is the exported name, in this case `helloWorld`. Whatever function we want the cloud function to run, we pass as a parameter into `functions.https.onCall`. The function that is passed into `functions.https.onCall` gets passed in 2 parameters: `data`, which is the data that gets passed into the cloud function (when it's invoked/called), and `context`, which has the authentication of the user who invoked the cloud function (you can access the authentication data via `context.auth` and the uid from `context.auth.uid`). Whatever is returned by the function that is passed into `functions.https.onCall` is returned to the React application wrapped in a data attribute, like the following.

```json
{
  data: { hello: 'world' }
}
```

**Local functions emulator/Deploying cloud functions**:

**Be careful with running `firebase deploy` now!** This will deploy both your cloud functions **AND** your hosted website. If you only want to deploy your hosted website, run `firebase deploy --only hosting`!

### Resources

* More on callable cloud functions: https://firebase.google.com/docs/functions/callable#web
* Admin SDK, how to interact with Realtime Database directly: https://firebase.google.com/docs/reference/admin/node/admin.database.DataSnapshot

### Additional (optional) Tasks

## Once you're done

Fill out this [form]() when you're done! Make sure to deploy your app with `firebase deploy --only hosting`, so I can take a look. It'll notify me to review your work and let me know you finished.

Form link: 