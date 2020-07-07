# New material to come!

This week we’ll be covering security: how to protect your application’s data and to think thoroughly about who has access to your user's data. Security may not seem like the most interesting topic, but it’s super imperative to consider and understand.

## Video

Again, the videos are split up as follows (they are also linked in their respective sections below):

* [Firebase Security Rules](): How to protect your Firebase Realtime Database with Security Rules
* [Intro to Firebase Cloud Functions](): Covers cloud functions in the context of security conceptually and how to set them up in our application.
* [Firebase Cloud Functions](): Write our first cloud function to get homepage data and call it from our React application

You can find the slides here: [Slides](https://docs.google.com/presentation/d/17OQNkSMR7uQ0NJYxDFqmcATUxQb4ket3CGCKGSsrSPQ/edit?usp=sharing)

## Week 5 Solution

* **Video and solutions will be posted later**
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

### TASK #1

### Additional (optional) Tasks

## Intro to Firebase Cloud Functions + Set-up

Link to [Video]()

### Resources

* More in depth introduction to Firebase Security rules: https://firebase.google.com/docs/database/security/securing-data
* Full Security Rules Reference: https://firebase.google.com/docs/reference/security/database

## Firebase Cloud Functions

Link to [Video]()

### Additional (optional) Tasks

## Once you're done

Fill out this [form]() when you're done! Make sure to deploy your app with `firebase deploy --only hosting`, so I can take a look. It'll notify me to review your work and let me know you finished.

Form link: 