Welcome to the viewing_party_lite_7 wiki!

## User Stories/Requirements

### Landing Page
```
When a user visits the root path they should be on the landing page ('/') which includes:
- Title of Application
- Button to Create a New User
- List of Existing Users which links to the users dashboard
- Link to go back to the landing page (this link will be present at the top of all pages)
```
### User Registration Page
```
When a user visits the '/register' path they should see a form to register.

The form should include:
- Name
- Email (must be unique)
- Register Button

Once the user registers they should be taken to a dashboard page '/users/:id', where :id is the id for the user that was just created.
```
### User Dashboard Page
```
When I visit '/users/:id' where :id is a valid user id,
I should see:
- "<user's name>'s Dashboard" at the top of the page
- A button to Discover Movies*
- A section that lists viewing parties**

*more instructions on this in the Dashboard:Discover Movies issue.
**more instructions on this in the Dashboard:Viewing Parties issue.
```
### Dashboard: Discover Movies
```
As a user,
When I go to a user dashboard,
and click "Discover Movies" button,
I am redirected to a discover page '/users/:id/discover', where :id is the user id of the user who's dashboard I was just on.
```
### Discover Movies Page
```
- As an user,
- When I visit the '/users/:id/discover' path, where :id, is the id of a valid user,
- I should see
  - Button to Discover Top Rated Movies
  - A text field to enter keyword(s) to search by movie title
  - A Button to Search by Movie Title
- Details When the user clicks on the Top Rated Movies OR the search button, they should be taken to the movies results page (more details of this on the Movies Results Page issue.

The movies will be retrieved by consuming [The MovieDB API](https://developers.themoviedb.org/3/getting-started/introduction)
```

### Movies Results Page
```
When I visit the discover movies page,
and click on either the Top Movies button or the Search button,
I should be taken to the movies results page (users/:user_id/movies) where I see:

- Title (As a Link to the Movie Details page)
- Vote Average of the movie

Details: There should only be a maximum of 20 results. The above details should be listed for each movie.

I should also see a button to return to the Discover Page.
```

### Movie Details Page

```
When I visit a movie's detail page (/users/:user_id/movies/:movie_id where :id is a valid user id,
I should see

 Button to create a viewing party
 Button to return to the Discover Page
Details This viewing party button should take the user to the new viewing party page (/users/:user_id/movies/:movie_id/viewing-party/new)

And I should see the following information about the movie:

 Movie Title
 Vote Average of the movie
 Runtime in hours & minutes
 Genre(s) associated to movie
 Summary description
 List the first 10 cast members (characters&actress/actors)
 Count of total reviews
 Each review's author and information
Details: This information should come from 3 different endpoints from [The Movie DB API](https://developers.themoviedb.org/3/getting-started/introduction)
```