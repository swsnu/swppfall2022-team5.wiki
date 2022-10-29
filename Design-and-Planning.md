# Document Revision History

```
Rev. 1.0 2022-10-29 - initial version
```

<h1>System Architecture</h1>
<p><img src="https://shinhongpark.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fc88a165b-e16d-42e2-a4fc-83c206bb8d4d%2FUntitled.png?table=block&id=36bcd96b-cf3f-4123-9984-ea9f1e117a74&spaceId=78229e4d-dcd0-4f9b-9f5b-681062831227&width=2000&userId=&cache=v2" alt="Untitled"></p>
<h1>Model</h1>
<p><img src="https://shinhongpark.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fbdfbb5c8-3cdd-464c-9f58-adbf1fa64ada%2FUntitled.png?table=block&id=0bc95135-f43f-412b-b6f2-969b6158fce8&spaceId=78229e4d-dcd0-4f9b-9f5b-681062831227&width=2000&userId=&cache=v2" alt="Untitled"></p>
<h1>View</h1>
<p><img src="https://user-images.githubusercontent.com/75843256/198821923-a82e62f3-4eb5-4ed6-9cbb-1b733fe171a2.png" alt="Untitled"></p>
<ol>
<li>Sign in (<code>/signin</code>)
<ul>
<li>If user has not logged in, redirected to sign in page</li>
</ul>
</li>
<li>Sign up (<code>/signup</code>)
<ul>
<li>Sign up a new user</li>
<li>Get <code>username</code> , <code>email</code> and <code>password</code> as user input</li>
</ul>
</li>
<li>Explore (<code>/explore</code>)
<ul>
<li>List all <code>Trace</code> s other users shared.</li>
<li>Each block of <code>Trace</code> shows the thumbnail image, a few preview images, brief <code>Footprint</code> information, uploaded users nickname, and <strong>Like button</strong>.</li>
<li>The <code>Trace</code> you liked will be scrapped into <strong>Liked Traces page.</strong></li>
<li>Users can access detailed information of the <code>Trace</code> when they click each <code>Trace</code> block. (Navigate to <strong>Trace</strong> <strong>Detail page</strong>.)</li>
</ul>
</li>
<li>Create Trace (<code>/footprints/create?date=2022-10-20</code>)
<ul>
<li>User uploads a set of photo taken on the date. Any photo not taken on the date is ignored.</li>
<li>If the user clicks Done button, upload the photos to the server.</li>
<li>The server responds with image urls and other metadata. The client processes the data and reconstruct the create view with pre-filled data.</li>
</ul>
</li>
<li>Trace Detail (<code>/footprints?date=2022-10-20</code>)
<ul>
<li>Given the <code>date</code> as a query parameter, show the trace (i.e. the list of footprints that belongs to the trace) on the specific date.</li>
<li>User can navigate through different dates with a calendar view.</li>
<li>If the user clicks Plus button with a selected date, navigate to <em>Create Trace</em> page.</li>
</ul>
</li>
<li>Footprint Detail (<code>/trace/&lt;trace_id&gt;/&lt;footprint_id&gt;</code>)
<ul>
<li>Display <code>memo</code> of this footprint</li>
<li>Display <code>photo</code>s and <code>place</code>s of this footprint</li>
<li>If user clicks edit button, navigate to Footprint Edit page.</li>
<li>If user clicks delete button, navigate to Trace Detail page.</li>
</ul>
</li>
<li>Footprint Edit (<code>/trace/&lt;trace_id&gt;/&lt;footprint_id&gt;/edit</code>)
<ul>
<li>Let users edit footprint.</li>
<li>User can edit <code>memo</code> of the footprint and <code>place</code> of each photos.</li>
<li>If user clicks confirm button, navigate to Footprint Detail page.</li>
</ul>
</li>
<li>My Trace List(<code>/my/traces</code>)
<ul>
<li>Display user’s trace list</li>
<li>If user clicks a <code>trace</code>, navigate to Trace Detail page.</li>
</ul>
</li>
<li>Followers (<code>/my/followers</code>)
<ul>
<li>Display users profile icon and summary following current user</li>
<li>If user clicks a <code>profile</code> of user, navigate to clicked user’s <code>My Trace List</code> page.</li>
</ul>
</li>
<li>Followings (<code>/my/followings</code>)
<ul>
<li>Display users profile icon and summary the user following.</li>
<li>If user clicks a <code>profile</code> of user, navigate to clicked user’s <code>My Trace List</code> page.</li>
</ul>
</li>
<li>Liked Trace List (<code>/my/liked_traces</code>)
<ul>
<li>Display <code>trace</code>s that user liked.</li>
<li>If user clicks <code>trace</code>, navigate to Trace Detail page.</li>
</ul>
</li>
</ol>
<h1>Controller</h1>
<p><img src="https://shinhongpark.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F37194887-3131-4e52-8c02-0e334ad320ad%2FUntitled.png?table=block&id=0893ce41-fdaa-4760-82a7-21e0085f1951&spaceId=78229e4d-dcd0-4f9b-9f5b-681062831227&width=2000&userId=&cache=v2" alt="Untitled"></p>
<p>The controller design is as shown above. It shows the request - response flow between our views and models. Those urls between the arrows represent REST API endpoints used to interact with models. The models are serialized as corresponding JSON object, and sent through request(response) body.</p>
<h1>Design Details</h1>
<h2>Frontend Design</h2>
<h3>Frontend Components</h3>
<p>The frontend components are shown in the diagram below.</p>
<p><img src="https://shinhongpark.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F8b292a08-8f45-46a8-a040-53679c0c8515%2FUntitled.png?table=block&id=7112006f-4425-44bf-aa8a-04c0f4795740&spaceId=78229e4d-dcd0-4f9b-9f5b-681062831227&width=2000&userId=&cache=v2" alt="Untitled"></p>
<h3>Frontend Algorithms</h3>
<p>Sign In</p>
<ul>
<li>onClickSignInButton(username: string, password: string): Call backend signin api. If accepted, redirect to My Trace List page, otherwise alert the user.</li>
<li>onClickSignupButton(): Redirect to Sign Up page.</li>
</ul>
<p>Sign Up</p>
<ul>
<li>onClickBackButton(): Redirect to Sign In page.</li>
<li>onClickSignupButton(username: string, password1: string, password2:string): If passsword1 and password2 are equal, call backend signup api. If accepted, redirect to My Trace List page. If password1 and password2 are different or sign up is rejected, alert the user.</li>
</ul>
<p>Trace Detail</p>
<ul>
<li>onAddPlaceButton(): Call system photo upload api.</li>
<li>onClickFollowed(): Redirect to Followed Users page.</li>
<li>onClickFollowing(): Redirect to Following Users page.</li>
<li>onClickExplore(): Redirect to Explore page.</li>
<li>onClickFootPrint(footprintId: number): Redirect to Footprint Detail page of given id.</li>
<li>onClickCreate(userId: number, date: Datetime): Redirect to Create Trace page using userId and date</li>
</ul>
<p>Footprint Detail</p>
<ul>
<li>onClickBackButton(): return back to Trace Detail component (redirect to My Traces, Trace Detail, Explorer page depend on situation)</li>
<li>onClickEditButton(footPrintId: number): Redirect to Edit Footprint page of given Footprint (by ID)</li>
</ul>
<p>Followed Users</p>
<ul>
<li>onClickUser(userId: number): Redirect to other user’s My Traces page, matched to userId.</li>
</ul>
<p>Followed Users</p>
<ul>
<li>onClickUser(userId: number): Redirect to other user’s My Traces page, matched to userId.</li>
</ul>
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


<h2>Backend Design</h2>


Model | API (/api/v1/…) | GET | POST | PUT | DELETE
-- | -- | -- | -- | -- | --
User | /signup | X | Register user | X | X
  | /signin | X | Log in | X | X
  | /signout | X | Sign out | X | X
  | /user/<user_id> | Get user’s information | X | X | X
  | /user/<user_id>/followers | Get user’s follower list | X | X | X
  | /user/<user_id>/followings | Get user’s following list | X | X | X
Trace | /traces | Get other’s trace list | X | X | X
  | /traces/<trace_id> | Get Trace Detail by trace ID (other’s trace) | X | X | X
  | /user/<user_id>/traces | Get user’s Trace List | X | X | X
  | /user/<user_id>/liked | Get user’s Liked Trace List | Like other user’s Trace | X | Unlike other user’s Trace
Footprint | /footprints/<footprint_id> | Get Footprint Detail | X | Edit Footprint | Delete Footprint
  | /footprints?date=2022-10-20 | Get my footprints filtered by date | X | X | X
  | /footprints | Get all my footprints (paginated) | Add footprints | X | X


<h1>Implementation Plan</h1>
<p><img src="https://shinhongpark.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F24bb7d70-b66c-4f1f-95e3-f4a8b63205a8%2FUntitled.png?table=block&id=31fe596e-63cd-4e81-8574-619f73ab2b8d&spaceId=78229e4d-dcd0-4f9b-9f5b-681062831227&width=2000&userId=&cache=v2" alt="Untitled"></p>


Feature | Difficulty(1~5) | Estimated Time (hour) | Sprints | Person | Challenge
--- | --- | --- | --- | --- | --- 
Trace Detail | 1 | 3 | 2 | 박신홍, 이현성, |  
Upload Footprint | 2 | 6 | 2 | 양주현, 우혁준, | API request with images 
Other’s Trace List | 1 | 6 | 3 | 우혁준, 이현성, |  
Place Recommendation | 5 | 7 | 3 | 박신홍, 양주현, 이현성, 우혁준, | Algorithm to select proper place, Utilize map API 
Like Trace | 1 | 2 | 4 | 양주현, |  
Followers/Following | 2 | 3 | 4 | 이현성, |  
Edit Footprint | 2 | 5 | 4 | 우혁준, |  
Authentication | 3 | 6 | 4 | 박신홍, 양주현, |  
Enhance Place Recommendation  | 5 | 8 | 5 | 양주현, 이현성, 박신홍, 우혁준, | Enhancing the algorithm 
Text Sentiment Analysis | 4 | 8 | 5 | 이현성, 우혁준, | CLOVA API 
CI/CD and Deploy | 2 | 10 | 5 | 박신홍, 양주현, | GitHub actions 


<h1>Testing Plan</h1>
<h2>Unit Testing</h2>
<p>Test on every units (classes, functions). We will try to achieve 85+% coverage.</p>
<ul>
<li>Frontend (React)
<ul>
<li>Jest</li>
</ul>
</li>
<li>Backend (Springboot)
<ul>
<li>Junit 5</li>
</ul>
</li>
</ul>
<h2>Functional Testing</h2>
<p>Test on every APIs we use in our service. We will try to achieve 85+% coverage.</p>
<ul>
<li>Frontend (React)
<ul>
<li>Jest</li>
</ul>
</li>
<li>Backend (Springboot)
<ul>
<li>Junit 5</li>
</ul>
</li>
</ul>
<h2>Acceptance &amp; Integration Testing</h2>
<ul>
<li>CI
<ul>
<li>Github action</li>
</ul>
</li>
</ul>
