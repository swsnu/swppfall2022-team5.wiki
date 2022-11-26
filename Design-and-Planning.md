# Design and Planning

```
Rev. 1.0 2022-10-29 - initial version
Rev. 1.1 2022-11-13 - after sprint 3
Rev. 1.2 2022-11-26 - after sprint 4
```

# System Architecture

![Untitled](Design%20and%20Planning%205aaf7f0fa88c44549153945102479d13/Untitled.png)

# Model

![Untitled](Design%20and%20Planning%205aaf7f0fa88c44549153945102479d13/Untitled%201.png)

# View

![Untitled](Design%20and%20Planning%205aaf7f0fa88c44549153945102479d13/Untitled%202.png)

1. Sign in (`/signin`)
    - If user has not logged in, redirected to sign in page
2. Sign up (`/signup`)
    - Sign up a new user
    - Get `username` , `email` and `password` as user input
3. Explore (`/explore`)
    - List all `Trace` s other users shared.
    - Each block of `Trace` shows the thumbnail image, a few preview images, brief `Footprint` information, uploaded users nickname, and **Like button**.
    - The `Trace` you liked will be scrapped into **Liked Traces page.**
    - Users can access detailed information of the `Trace` when they click each `Trace` block. (Navigate to **Trace** **Detail page**.)
4. Create Trace (`/footprints/create?date=2022-10-20`)
    - If the user clicks Done button, upload the photos to the server.
    - The server responds with image urls and other metadata. The client processes the data and reconstruct the create view with pre-filled data.
5. Trace Detail (`/footprints?date=2022-10-20`)
    - Given the `date` as a query parameter, show the trace (i.e. the list of footprints that belongs to the trace) on the specific date.
    - User can navigate through different dates with a calendar view.
    - If the user clicks Plus button with a selected date, navigate to *Create Trace* page.
6. Footprint Detail (`/trace/<trace_id>/<footprint_id>`)
    - Display `memo` of this footprint
    - Display `photo`s and `place`s of this footprint
    - If user clicks edit button, navigate to Footprint Edit page.
    - If user clicks delete button, navigate to Trace Detail page.
7. Footprint Edit (`/trace/<trace_id>/<footprint_id>/edit`)
    - Let users edit footprint.
    - User can edit `memo` of the footprint and `place` of each photos.
    - If user clicks confirm button, navigate to Footprint Detail page.
8. My Trace List(`/my/traces`)
    - Display user’s trace list
    - If user clicks a `trace`, navigate to Trace Detail page.
9. Followers (`/my/followers`)
    - Display users profile icon and summary following current user
    - If user clicks a `profile` of user, navigate to clicked user’s `My Trace List` page.
10. Followings (`/my/followings`)
    - Display users profile icon and summary the user following.
    - If user clicks a `profile` of user, navigate to clicked user’s `My Trace List` page.
11. Liked Trace List (`/my/liked_traces`)
    - Display `trace`s that user liked.
    - If user clicks `trace`, navigate to Trace Detail page.

# Controller

![Untitled](Design%20and%20Planning%205aaf7f0fa88c44549153945102479d13/Untitled%203.png)

The controller design is as shown above. It shows the request - response flow between our views and models. Those urls between the arrows represent REST API endpoints used to interact with models. The models are serialized as corresponding JSON object, and sent through request(response) body.

# Design Details

## Frontend Design

### Frontend Components

The frontend components are shown in the diagram below.

![Untitled](Design%20and%20Planning%205aaf7f0fa88c44549153945102479d13/Untitled%204.png)

### Frontend Algorithms

Sign In

- onClickSignInButton(username: string, password: string): Call backend signin api. If accepted, redirect to My Trace List page, otherwise alert the user.
- onClickSignupButton(): Redirect to Sign Up page.

Sign Up

- onClickBackButton(): Redirect to Sign In page.
- onClickSignupButton(username: string, password1: string, password2:string): If passsword1 and password2 are equal, call backend signup api. If accepted, redirect to My Trace List page. If password1 and password2 are different or sign up is rejected, alert the user.

Trace Detail

- onAddPlaceButton(): Call system photo upload api.
- onClickFollowed(): Redirect to Followed Users page.
- onClickFollowing(): Redirect to Following Users page.
- onClickExplore(): Redirect to Explore page.
- onClickFootPrint(footprintId: number): Redirect to Footprint Detail page of given id.
- onClickCreate(userId: number, date: Datetime): Redirect to Create Trace page using userId and date

Footprint Detail

- onClickBackButton(): return back to Trace Detail component (redirect to My Traces, Trace Detail, Explorer page depend on situation)
- onClickEditButton(footPrintId: number): Redirect to Edit Footprint page of given Footprint (by ID)

Followed Users

- onClickUser(userId: number): Redirect to other user’s My Traces page, matched to userId.

Followed Users

- onClickUser(userId: number): Redirect to other user’s My Traces page, matched to userId.

Explore Traces

- onClickFilterByLocationButton(loc: string): Query traces by given loc in location field.
- onClickFilterByTagButton(tag: string): Query traces by given tag in tag field.

Edit Footprint

- onClickBackButton(): Redirect to the Trace Detail page of trace id belong to.
- onCLickConfirmButton(): Send a PUT to update footprint.

User Trace List

- onClickTagButton(tag: string): Query traces by given tag in tag field.
- onClickLocationButton(loc: string): Query traces by given loc in location field.
- onClickBackButton(): Redirect to User page.

## Backend Design

| Model | API (/api/v1/…) | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /signup | X | Register user | X | X |
|  | /signin | X | Log in | X | X |
|  | /signout | X | Sign out | X | X |
|  | /user/<user_id> | Get user’s information | X | X | X |
|  | /user/<user_id>/followers | Get user’s follower list | X | X | X |
|  | /user/<user_id>/followings | Get user’s following list | X | X | X |
| Trace | /traces | Get other’s trace list | X | X | X |
|  | /traces/<trace_id> | Get Trace Detail by trace ID (other’s trace) | X | X | X |
|  | /user/<user_id>/traces | Get user’s Trace List | X | X | X |
|  | /user/<user_id>/liked | Get user’s Liked Trace List | Like other user’s Trace | X | Unlike other user’s Trace |
| Footprint | /footprints/<footprint_id> | Get Footprint Detail | X | Edit Footprint | Delete Footprint |
|  | /footprints?date=2022-10-20 | Get my footprints filtered by date | X | X | X |
|  | /footprints | Get all my footprints (paginated) | Add footprints | X | X |

| Model | API (/api/v1/…) | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /signup | X | Register user | X | X |
|  | /signin | X | Sign in | X | X |
|  | /signout | Sign out | X | X | X |
|  | /user/<user_id> | Get user’s information | X | X | X |
|  | /user/<user_id>/followers | Get user’s follower list | X | X | X |
|  | /user/<user_id>/followings | Get user’s following list | X | X | X |
| Trace | /traces | Get all trace list | Create trace | X | X |
|  | /traces?date=2022-10-20 | Get trace on specific date | X | X | X |
|  | /traces/<trace_id> | Get Trace Detail
(Footprints) by trace ID | Create footprint on specified trace | X | Delete Trace |
|  | /user/<user_id>/traces | Get user’s Trace List | X | X | X |
|  | /user/<user_id>/traces/<date> | Get user’s trace on specific date | X | X | X |
|  | /user/<user_id>/liked | Get user’s Liked Trace List | Like other user’s Trace | X | Unlike other user’s Trace |
| Footprint | /footprints/<footprint_id> | Get Footprint Detail | X | Edit Footprint | Delete Footprint |

# Implementation Plan

![Untitled](Design%20and%20Planning%205aaf7f0fa88c44549153945102479d13/Untitled%205.png)

| Feature | Difficulty (1~5) | Estimated Time (hour) | Sprints | Person | Challenge |
| --- | --- | --- | --- | --- | --- |
| Trace Detail | 1 | 3 | 2 | 박신홍, 이현성, |  |
| Upload Footprint | 2 | 6 | 2 | 양주현, 우혁준, | API request with images |
| Other’s Trace List | 1 | 6 | 3 | 우혁준, 이현성, |  |
| Place Recommendation | 5 | 7 | 3 | 박신홍, 양주현, 이현성, 우혁준, | Algorithm to select proper place, Utilize map API |
| Like Trace | 1 | 2 | 4 | 양주현, |  |
| Followers/Following | 2 | 3 | 4 | 이현성, |  |
| Edit Footprint | 2 | 5 | 4 | 우혁준, |  |
| Authentication | 3 | 6 | 4 | 박신홍, 양주현, |  |
| Enhance Place Recommendation  | 5 | 8 | 5 | 양주현, 이현성, 박신홍, 우혁준, | Enhancing the algorithm |
| Text Sentiment Analysis | 4 | 8 | 5 | 이현성, 우혁준, | CLOVA API |
| CI/CD and Deploy | 2 | 10 | 5 | 박신홍, 양주현, | GitHub actions |

# Testing Plan

## Unit Testing

Test on every units (classes, functions). We will try to achieve 85+% coverage.

- Frontend (React)
    - Jest
- Backend (Springboot)
    - Junit 5
    

## Functional Testing

Test on every APIs we use in our service. We will try to achieve 85+% coverage.

- Frontend (React)
    - Jest
- Backend (Springboot)
    - Junit 5

## Acceptance & Integration Testing

- CI
    - Github action
    - SonarCloud
    - Coveralls

---

### Modified

- Database
    - Remove Memo Table, just field of Footprint Table.