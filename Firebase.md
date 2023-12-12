This project use Firebase as real time database.

_To learn about how to setup Firebase check out tutorials or their docs: [Firebase Documentation](https://firebase.google.com/docs/)_

## .env

For local development create a `.env` file on the root of your project called `.env.local` file with your Firebase API key:

```console
NEXT_PUBLIC_FIREBASE_API_KEY=YourKey
```
For production save your key in a server. 
Vercel for example has ```Environment Variables``` available to save keys. You can read more in their docs: [Vercel Documentation](https://vercel.com/docs/projects/environment-variables )

## firebaseConfig.js

Once you have created a Firebase project you will receive several id's and web links that needs to be added to the Firebase config file in the project to be able connect with the database.

```const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain: 'project.domain.com',
  projectId: 'ID',
  storageBucket: 'project.domain.com',
  messagingSenderId: 'MS ID',
  appId: 'APP ID',
  measurementId: 'M ID',
};
```