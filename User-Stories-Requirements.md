Here are all of the User Stories/Requirements for this project. You can find the original requirements [here](https://github.com/turingschool-examples/viewing_party_lite/projects/1).

## Landing Page

When a user visits the root path they should be on the landing page (`'/'`) which includes:
- Title of Application
- Button to Create a New User
- List of Existing Users which links to the users dashboard
- Link to go back to the landing page (this link will be present at the top of all pages)

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_landing.png)

---

## User Registration Page

When a user visits the `'/register'` path they should see a form to register.

The form should include:
- Name
- Email (must be **unique**)
- Register Button

Once the user registers they should be taken to a dashboard page `'/users/:id'`, where `:id` is the id for the user that was just created.

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_registration.png)

---

## User Dashboard Page

- When I visit `'/users/:id'` where `:id` is a valid user id,
- I should see:
  - "**<user's name>'s Dashboard**" at the top of the page
  - A button to Discover Movies*
  - A section that lists viewing parties**

*_more instructions on this in the `Dashboard:Discover Movies` issue._

**_more instructions on this in the `Dashboard:Viewing Parties` issue._

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_dashboard.png)

---

## Dashboard: Discover Movies

- As a user,
- When I go to a user dashboard,
- and click the `Discover Movies` button,
- I am redirected to a discover page (`'/users/:id/discover'`), where `:id` is the user id of the user who's dashboard I was just on.

---

## Discover Movies Page

- As an user,
- When I visit the `'/users/:id/discover'` path, where `:id`, is the id of a valid user,
- I should see
  - Button to Discover Top Rated Movies
  - A text field to enter keyword(s) to search by movie title
  - A Button to Search by Movie Title

_**Details**: When the user clicks on the Top Rated Movies OR the search button, they should be taken to the movies results page (more details of this on the Movies Results Page issue._

The movies will be retrieved by consuming [The MovieDB API](https://developers.themoviedb.org/3/getting-started/introduction)

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_discover.png)

---

## Movies Results Page

- When I visit the discover movies page,
- and click on either the **Top Movies** button or the **Search** button,
- I should be taken to the movies results page (`'users/:user_id/movies'`) where I see:
  - **Title** (As a Link to the Movie Details page)
  - **Vote Average** of the movie
- I should also see a button to return to the Discover Page.

_**Details**: There should only be a maximum of 20 results. The above details should be listed for each movie._

_Displaying results from top rated search_

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_movie_top40_index.png)

_Displaying results from keyword title search_

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_movie_search_index.png)

---

## Movie Details Page

- When I visit a movie's detail page (`'/users/:user_id/movies/:movie_id'`) where `:id` is a valid user id,
- I should see
  - Button to create a viewing party
  - Button to return to the Discover Page

_**Details**: This viewing party button should take the user to the new viewing party page (`'/users/:user_id/movies/:movie_id/viewing-party/new'`)_

And I should see the following information about the movie:
- Movie Title
- Vote Average of the movie
- Runtime in hours & minutes
- Genre(s) associated to movie
- Summary description
- List the first 10 cast members (characters&actress/actors)
- Count of total reviews
- Each review's author and information

_**Details**: This information should come from 3 different endpoints from [The Movie DB API](https://developers.themoviedb.org/3/getting-started/introduction)_

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_movie_show.png)

---

## New Viewing Party Page

- When I visit the new viewing party page (`'/users/:user_id/movies/:movid_id/viewing-party/new'`), where `:user_id` is a valid user's id,
- I should see the name of the movie title rendered above a form with the following fields:
  - Duration of Party with a default value of movie runtime in minutes; (_a viewing party should NOT be created if set to a value less than the duration of the movie_)
  - When: field to select date
  - Start Time: field to select time
  - Checkboxes next to each existing user in the system
  - Button to create a party

_**Details**: When the party is created, the user should be redirected back to the dashboard where the new event is shown. The event should also be listed on any other user's dashboards that were also invited to the party._

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_new_viewing_party.png)

---

## Dashboard: Viewing Party

As a user,

When I visit a user dashboard,

I should see the viewing parties that the user has been invited to with the following details:
- Movie Image
- Movie Title, which links to the movie show page
- Date and Time of Event
- Who is hosting the event
- A list of users invited, with my name in bold

I should also see the viewing parties that the user has created with the following details:
- Movie Image
- Movie Title, which links to the movie show page
- Date and Time of Event
- That I am the host of the party
- List of friends invited to the viewing party

![](https://backend.turing.edu/module3/projects/viewing_party_lite/assets/vpl_dashboard.png)