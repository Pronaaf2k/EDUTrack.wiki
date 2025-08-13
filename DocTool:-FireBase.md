

# Firebase Documentation - DocTool

## Introduction

Firebase is Google's mobile and web application development platform that provides backend services like:

* Realtime NoSQL database
* User authentication
* Cloud storage
* Hosting
* Analytics
* Machine learning APIs

It's particularly popular for rapid prototyping and serverless architectures.

## Documentation

[[Click here for Firebase documentation](https://firebase.google.com/docs)](https://firebase.google.com/docs)

## Installation & Usage

### How to install Firebase

For Node.js projects:

```bash
npm install firebase
```

### How to create Firebase documentation?

1. Initialize Firebase in your project.
2. Use `firebase-docs` for auto-generation.
3. Deploy to Firebase Hosting.

```bash
firebase init
firebase deploy
```

### Source Code

For Firebase initialization:

```javascript
const firebase = require('firebase');
const config = {
    apiKey: "your-api-key",
    authDomain: "your-auth-domain",
    databaseURL: "your-database-url",
    projectId: "your-project-id",
    storageBucket: "your-storage-bucket",
    messagingSenderId: "your-sender-id",
    appId: "your-app-id"
};

firebase.initializeApp(config);

```

### Produced Documentation

Here are the documentation files created for the Firebase initialization:

EDUTrack/client/src/firebase/auth.ts/

```

import { signInWithEmailAndPassword, signOut } from "firebase/auth"; // Make sure signOut is imported
import { collection, query, where, getDocs } from "firebase/firestore";
import { auth, db } from "../firebase-config";

export const signInUser = async (customId: string, password: string) => {
  // 1. Find the user document in Firestore based on the customId
  const usersRef = collection(db, "users");
  const q = query(usersRef, where("customId", "==", customId));
  
  const querySnapshot = await getDocs(q);

  if (querySnapshot.empty) {
    // If no user is found with that customId, throw an error.
    console.error("No user found with customId:", customId);
    throw new Error("Invalid username or password.");
  }

  // 2. Get the user's data, including the dummy email
  const userData = querySnapshot.docs[0].data();
  const email = userData.email;

  if (!email) {
    // This is a data integrity check
    console.error("User document is missing the email field.");
    throw new Error("User account is not configured correctly. Please contact an admin.");
  }

  try {
    // 3. Use the retrieved email and the provided password to sign in with Firebase Auth
    const userCredential = await signInWithEmailAndPassword(auth, email, password);
    const user = userCredential.user;
    
    console.log("Firebase Auth sign-in successful for:", user.uid);

    // 4. Return the user data along with the role from Firestore
    return {
      uid: user.uid,
      email: user.email,
      role: userData.role,
      customId: userData.customId,
    };
  } catch (error: any) {
    // If Firebase Auth fails (e.g., wrong password), throw a user-friendly error.
    console.error("Firebase Auth sign-in error:", error.code);
    throw new Error("Invalid username or password.");
  }
};

// **FIX:** Add the missing signOutUser function
export const signOutUser = async () => {
  try {
    await signOut(auth);
    console.log("User signed out successfully.");
  } catch (error) {
    console.error("Error signing out:", error);
    throw new Error("Could not log out. Please try again.");
  }
};
```

## Pros & Cons of Firebase

### Why Firebase?

* **Real-time updates**: Sync data instantly across clients.
* **Scalability**: Handles traffic spikes effortlessly.
* **Authentication**: Supports Google, Facebook, and email/password.
* **Free tier**: Generous limits for small projects.

### Why Not Firebase?

* **Cost**: Pricing scales with usage (watch for read/write operations).
* **Limited queries**: No SQL-like joins or complex queries.
* **Vendor lock-in**: Migrating away requires significant effort.

Despite limitations, Firebase is ideal for rapid prototyping and full-stack apps.


