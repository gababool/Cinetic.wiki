# Requirements

## Core Functionality

### Movie Database
* System maintains a database of movies with metadata (title, year, genres, director, cast, runtime, IMDb ID, TMDB ID)
* Database is seeded with ~5,000-10,000 popular movies from TMDB API
* New movies are automatically added when encountered in user uploads

### Single User Recommendations
* User uploads IMDb ratings CSV file. Watchlist CSVs are not utilized for single users
* System parses the files and extracts movie ratings
* User selects a mood/preference (Fun/Comedy, Thrilling, Chill, Epic, Short & Sweet, Classic Night, Surprise Me)
* System generates 5-10 movie recommendations with explanations
* Recommendations use hybrid approach: collaborative filtering + content-based filtering + mood preferences

### Group Recommendations
* User creates a group session and receives a shareable link
* Multiple users join the session via the link
* Each participant uploads their IMDb ratings and watchlists (optional)
* Session host optionally selects a shared mood preference for the group
* System finds movies that would appeal to the entire group (common ground)
* Recommendations include explanations like "On User1 and User2's watchlist" or "Similar users enjoyed this"

### Recommendation Explanations

* Each recommendation includes why it was suggested
* Examples: "Users who liked X and Y also liked this", "On 2 users' watchlists", "Highly rated sci-fi matching your preferences"

## Technical Requirements

### Data Processing
* Parse IMDb ratings.csv format (movie ID, rating, date)
* Parse IMDb watchlist.csv format (movie ID, title, etc.)
* Match IMDb IDs to movies in database via TMDB API
* Handle movies not yet in database by fetching metadata

### Recommendation Engine
* Collaborative filtering using matrix factorization (SVD or similar)
* Content-based filtering using movie metadata (genres, directors, cast, year)
* Popularity weighting using TMDB vote counts and ratings as a supporting factor
* Hybrid model combining collaborative, content-based, and popularity with tunable weights
* Mood-based filtering applied to final recommendations
* Group consensus algorithm that avoids movies anyone would dislike or have seen

### Minimum Data Requirements
* Recommend for users with 10+ ratings using collaborative + content filtering
* Recommend for users with <10 ratings using content-based + popularity fallback
* Leverage watchlist heavily when ratings are sparse

## Optional Features

### User Accounts
* Users can create accounts to save their ratings/watchlist
* No need to re-upload IMDb files each time
* Can manually add individual ratings or watchlist items
* Can provide feedback on recommendations to improve future suggestions

### Feedback Loop
* Logged-in users can rate whether they liked recommended movies
* Feedback is used to retrain/adjust recommendation model

## Non-Functional Requirements

### Performance
* Recommendations generated within 5-10 seconds for single user
* Group recommendations within 15 seconds for up to 5 users
* CSV files up to 10MB supported

### Usability
* Simple, intuitive interface
* Clear instructions for downloading IMDb data
* Mobile-friendly design

## Development Approach

* Build recommendation engine first using MovieLens test data
* Add CSV upload and session-based recommendations second
* Add user accounts last (optional convenience feature)

## Out of Scope (For Now)

* Streaming service availability checking
* Social features beyond group sessions
* Advanced filtering (decade, language, country)
* Movie reviews or detailed information pages