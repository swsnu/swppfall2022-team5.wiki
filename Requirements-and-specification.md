# Footprinter <!-- omit in toc -->

- [Project Abstract](#project-abstract)
- [Document Revision History](#document-revision-history)
- [Target Customer](#target-customer)
- [Competitive Landscape](#competitive-landscape)
  - [Competitors](#competitors)
  - [Differences](#differences)
- [User Stories](#user-stories)
  - [Sign In Page](#sign-in-page)
  - [Sign Up Page](#sign-up-page)
  - [Home Page](#home-page)
  - [Create Page](#create-page)
  - [Trace Editing Page](#trace-editing-page)
  - [Trace Detail Page](#trace-detail-page)
  - [Explore Page](#explore-page)
  - [User Page](#user-page)
  - [Liked Traces Page](#liked-traces-page)
- [Sprint Overview](#sprint-overview)
  - [Sprint 2](#sprint-2)
  - [Sprint 3](#sprint-3)
  - [Sprint 4](#sprint-4)
  - [Sprint 5](#sprint-5)
- [User Interface Requirements](#user-interface-requirements)

## Project Abstract 

Have you ever wanted to keep a journal of the places you loved, but ended up giving it up because you found it involving too much effort? Or have you ever wanted to know where other people usually hang out, especially when you plan for a date? That's where *Footprinter* comes in. *Footprinter* makes it a breeze to keep track of your trip, by extensively utilizing the metadata of every photo you've taken and uploaded.

With *Footprinter*, you can upload the photos of the places you've visited on a specific day, and *Footprinter* will analyze the metadata and create footprints for you. In particular, *Footprinter* will predict the place(e.g. restaurant, coffee shop) at which the photo was taken.

You can upload photos of the places and write a simple comment you'd like to share or remember. *Footprinter* will automatically create a trace — a collection of footprints — which basically summarizes all the activities you've done on that day. Moreover, you can explore traces shared by other users. You may want to press a like button if it was helpful and scrap that trace for later use.

## Document Revision History

- 2022.10.11: Initial Commit
- 2022.11.13: First Revision
- 2022.11.26: Second Revision

## Target Customer

Target customer of our service are as follows:
- Couples who want to record and share their memories.
- Anyone who wants to keep a journal for their favorite places.
- Anyone who often has a hard time planning a day trip.

## Competitive Landscape

### Competitors

- Date Pop: Developers plan their own travel routes and share them with users. It is simply a platform that promotes travel routes and sells tourism products.
- Perfect day: If you choose an area, it recommends a place to go, and you can combine several places into a travel route. Other users may recommend places, but advertisements may exist.
- Instagram: A social networking service that shares photos with others by hashtagging them. Rather than recording the trip, the purpose is to show it to others.
- Google Timeline: A feature provided by Google Maps that collects metadata of the photos taken by users and creates a timeline view for users.

### Differences

- Unlike competitors, `Footprinters` focuses on recording where you went. You can effortlessly keep your travel diary with pictures and simple comments.
- You can record the exact location, not the coordinates, using the metadata of the photo and the online map API.
- `Footprinters` visualizes the places you have been so far that you can see them at a glance on the map, helping you remember your past trips or plan for the future trip.
- You can get detailed travel route information, without advertisements, through other people's memories.
- Unlike Google Timeline, `Footprinters` allows you to share your footprints, collect and explore others' footprints, etc.

## User Stories


### Sign In Page

- Feature: Sign In
- Actors: User who wants to record their travel
- Precondition: The user is logged-out
- Trigger:
    - Logged-out user enters `Footprinters` service
    - Logged-in user clicks on the Logout button
- Scenario
    - The user fills up ID, password and clicks `SignIn` button
    - When the user logs in successfully, navigate to **Home Page**
    - When the user clicks `SignUp` button, navigate to **Sign Up Page**
- Exceptions
    - User fails to login (wrong ID or wrong password)
- Acceptance Test
    - When the user fills out all the required fields correctly and clicks the sign in button, the user should see the home page.

### Sign Up Page

- Feature: Sign up
- Actors: User who wants to register `Footprinters` service
- Precondition: Not registered users
- Trigger
    - Logged-out user clicks on “sign up” button in **SignIn page**
- Scenario
    - The user enters their ID, password, and confirm password before clicking the sign up button.
    - When the signup is successful, navigate to **Home page**
- Exceptions
    - Invalid or duplicate ID
    - Invalid password format
- Acceptance Test
    - After correctly filling out all required fields and clicking the "sign up" button, the user should see "Signup Successful."

### Home Page

- Feature: List all `Trace`s uploaded by the user
- Actors: All authenticated users
- Precondition: The user has to be a registered user and logged-in
- Trigger:
    - User signs in and is automatically redirected to this page.
    - User clicks on the home button in the navigation bar.
- Scenario:
    - The page displays a calendar and `Trace`s of the user.
    - Each component of `Trace` shows the thumbnail image, a few preview images, and brief `Footprint` information.
    - Users can access detail information of the `Trace` when they click each `Trace` component. (Navigate to Detail page.)
    - Calendar displays overall information of `Trace`s.
    - User can find a filter button to set options for which `Trace`s to show.
- Exceptions: When the user hasn’t uploaded any `Trace`s, the page displays a placeholder.
- Acceptance Test:
    - When user clicks `Trace`, navigate to **Detail page**
    - When user clicks + button, navigate to **Create page**
    - When user clicks explore button, navigate to **Explore page**
    - When user clicks logout button, navigate to **SignIn page** after logout

### Create Page

- Feature: Upload new `Trace`
- Actors: Travelers who want to record `Trace`
- Precondition: The user has to be a registered user and logged-in
- Trigger: The user clicks on the `+` button
- Scenario:
    - The user selects photos to upload.
    - The photos are automatically sorted by timestamp and the location information of the photos is automatically added. 
    - The user comments on each photo.
- Exceptions:
    - The user does not fill out all comments.
    - The user does not select any photo to upload.
    - When the metadata of photo does not exist, the user should fill out location info.
    - When user clicks the `cancle` button, page will confirm the user about it, and when user accepts navigate to **Homepage.**
- Acceptance Test:
    - The user selects one or more photos, and fills out all comments.
    - When the user click `create` button
    - Then the user should see `Your Trace created` and be redirected to detail page 
    

### Trace Editing Page

- Feature: Edit existing `Trace`
- Actors: The user who want to edit or delete `Trace`
- Trigger:
    - User clicks an edit button in the detail page.
- Scenario
    - The user interface vastly resembles the trace detail page.
    - The user adds a `Footprint` by adding a photo.
    - The user edits a comment of a single `Footprint`.
    - The user deletes the `Trace`.
- Exception
    - The user deletes all `Footprint`s, making the `Trace` empty.
    - The user deletes some comment, making the comment empty.
- Acceptance Test
    - When the user clicks **complete button**, user should see **detail page** with edited `Footprint` content.

### Trace Detail Page

- Feature: List all `Footprint`s that belong to a single `Trace`.
- Actors: Users who want to check out details of a `Trace`.
- Precondition: The user has to be authenticated.
- Trigger:
    - User clicks a `Trace` component in the home page or explore page.
- Scenario:
    - The page contains a map with pins of the `Footprint`s. It also has a scroll view, which lists all the `Footprint`s of the current `Trace`.
    - Each `Footprint` component includes an image view, user rating (displayed as stars), a text area for simple comments.
    - The user may scroll through the `Footprint`s and see the details of each `Footprint`, such as comments, ratings, etc.
    - If the current user is not the one who uploaded the `Trace`, additional scrap button should appear. When clicked, the `Footprint` added to the favorite places of the user.
    - (Optional) As the user scroll through the list, the focused `Footprint` may be highlighted in the map.
- Exceptions:
    - There are no `Footprint`s in the `Trace`.
- Acceptance Test:
    - When the user click **Scrap button**, the corresponding `Footprint` is added to the list of user favorites with an appropriate toast message.

### Explore Page

- Feature: List all `Trace`s other users shared.
- Actors: Users who want to explore other users `Trace` .
- Precondition: The user has to be authenticated
- Trigger:
    - User clicks a `Explore` button on the navigation bar.
- Scenario:
    - The page displays `Trace` s of other users shared.
    - Each block of `Trace` shows the thumbnail image, a few preview images, brief `Footprint` informations, uploaded users nickname, and **Like button**.
    - The `Trace` you liked will be scrapped into **Liked Traces page.**
    - Users can access detailed information of the `Trace` when they click each `Trace` block.
    (Navigate to **Detail page**.)
- Exceptions:
    - When clicked `Trace` no longer exists, the page should inform the `Trace` no longer exists.
- Acceptance Test:
    - When user clicks `Trace`, navigate to **Detail page**
    - When user clicks **Like button** of not-liked `Trace` , the `Trace` ’s **Like button** will be filled by color, and that `Trace` will be added in the **Liked Traces page**.
    - When user clicks Like button of liked `Trace` , the `Trace` ’s **Like button** will be blank, and `Trace` will be deleted in the **Liked Traces page**.
    - When clicked `Trace` no longer exists, it will alert “The selected `Trace` no longer exists”.

### User Page

- Feature: List all `Trace`s of a specified user.
- Actors: Users who want to see detailed information of specific user.
- Precondition: The user has to be authenticated.
- Trigger:
  - User clicks profile image of another user, anywhere in the app.
- Scenario:
  - The page displays public profile and `Trace`s of the user.
  - Each block of `Trace` shows the thumbnail image, a few preview images, brief `Footprint` informations.
- Acceptance Test:
  - When user clicks `Trace`, navigate to **Detail Page**.

### Liked Traces Page

- Feature: List all `Trace` s that user liked.
- Actors: User wants to explore the `Trace`s user liked
- Precondition: The user has to be authenticated.
- Trigger:
    - User clicked a `Liked Traces` button on navigation bar.
- Scenario
    - The page display `Trace` s user liked.
    - Each block of `Trace` shows the thumbnail image, a few preview images, brief `Footprint` information, uploaded users nickname, and **Like button**.
    - Users can access detailed information of the `Trace` when they click each `Trace` block.
    (Navigate to **Detail page**.)
    - If user click a **Like button**, the alert will confirm if user really wants to unlike the post, and if user confirms, the `Trace` will be unliked and deleted from **Liked Traces page**.
- Exceptions:
    - When clicked `Trace` no longer exists, the page should inform the `Trace` no longer exists, and delete from the **Liked Traces page.**
- Acceptance Test:
    - When user clicks `Trace`, navigate to **Detail page**
    - When user clicks Like button of liked `Trace` , the page should pop up the confirm (”Do you really want to unlike the `Trace`?”), and when user clicked Yes,  `Trace` ’s **Like button** will be blank, and `Trace` will be deleted in the **Liked Traces page**.
    - When clicked `Trace` no longer exists, it will alert “The selected `Trace` no longer exists”.

## Sprint Overview

### Sprint 2

- Project Initialization (React, Spring Boot, and other libraries)
- Connect frontend - backend APIs
- Basic authentication features
- Setup deployment pipeline(CI/CD) and deploy to AWS.
- Upload photos and create simple `Footprint`s and `Trace`s.

### Sprint 3

- Place recommendation on each `Footprint` using image file’s meta data and object detection.
- Features related to editing or deleting `Trace`.

### Sprint 4

- User Authentication
- Features related to showing other user’s `Trace`.
- Features related to sharing (likes, **Liked Trace page)**
- Features related to show information (Calendar)
- Delayed tasks

### Sprint 5

- Concentrate on completing the rest of the work perfectly
- Text Sentiment Analysis feat. CLOVA
- Increase accuracy of location prediction

## User Interface Requirements

![제목 없음-2022-10-07-2157](https://user-images.githubusercontent.com/33917774/195071581-1a50334c-9422-49d6-ad19-71ce5c8ef0ad.png)
