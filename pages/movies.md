[< Back](../README.md)

# Movies - User Guide

The Movies feature in KeepWatching allows you to manage your favorite movies, track what you've watched, and discover new films. This guide covers how to use the Movies page and Movie Details page to build and manage your personal movie collection.

## Table of Contents

- [Movies Page Overview](#movies-page-overview)
- [Filtering and Organization](#filtering-and-organization)
- [Managing Your Movie Collection](#managing-your-movie-collection)
- [Movie Details Page](#movie-details-page)
- [Movie Information](#movie-information)
- [Ratings](#ratings)
- [Movie Details Tabs](#movie-details-tabs)
- [Advanced Movie Management](#advanced-movie-management)
- [Tips for Effective Movie Management](#tips-for-effective-movie-management)

## Movies Page Overview

The Movies page serves as your personal movie library, displaying all the films you've added to your watchlist. Unlike TV shows, movies have a simpler tracking system focused on whether you've watched them or plan to watch them.

![Movies Screenshot](../images/movies/movies.png)

### Key Features:

- **Complete Movie Library**: View all your favorited movies in one organized list
- **Watch Status Tracking**: Simple watched/unwatched status for easy management
- **Smart Organization**: Movies are automatically sorted by watch status and title
- **Quick Actions**: Mark movies as watched or remove them from your favorites
- **Detailed Information**: Rich movie details including ratings, runtime, and streaming availability

## Filtering and Organization

### Filter Options

The Movies page provides targeted filtering options accessible through the **Filters** button in the toolbar.

![Movies Filter Options Screenshot](../images/movies/movies_filters.png)
![Movies Filter Screenshot](../images/movies/movies_with_filters.png)

#### Available Filters:

1. **Genre Filter**: Browse movies by genre (Action, Comedy, Drama, Horror, etc.)
2. **Streaming Service Filter**: Find movies available on a specific platform
3. **Watch Status Filter**: Organize by viewing status:
   - **Unaired**: Movies not yet released
   - **Not Watched**: Movies in your watchlist you haven't seen
   - **Watched**: Movies you've completed
4. **My Services Only**: A checkbox that narrows the list to movies available on any of the services you've selected as "mine" in [Preferences](manageAccount.md#preferences). Has no effect until you've selected at least one service there.

### Using Movie Filters

1. Click the **Filters** button in the top toolbar
2. Select your desired criteria from the filter panel
3. Combine multiple filters to create specific collections (e.g., "Unwatched Action movies on Netflix")
4. Use **Clear Filters** to reset and view your entire collection
5. Filter combinations are saved in the URL for easy bookmarking

![Movies Filter Chips Screenshot](../images/movies/movies_filters_chips.png)

### Smart Sorting

Movies are automatically organized in logical order:

1. **Unaired Movies**: Upcoming releases you're anticipating
2. **Not Watched**: Movies ready to watch in your backlog
3. **Watched**: Your completed movie collection

Within each category, movies are sorted alphabetically (ignoring articles like "The" and "A").

## Managing Your Movie Collection

### Movie List Display

Each movie in your collection shows comprehensive information:

![Movies List Item Screenshot](../images/movies/movies_list_item.png)

#### Movie Information Includes:

- **Poster Image**: Visual movie identification
- **Title and Description**: Movie synopsis and plot summary
- **Release Information**: Release date and year
- **Technical Details**: Runtime, MPA rating (G, PG, PG-13, R, etc.)
- **Genre Tags**: Category classifications
- **Streaming Services**: Where the movie is currently available
- **"On Your Services" Badge**: Appears next to the title when the movie is available on one of the services you've selected as "mine" in [Preferences](manageAccount.md#preferences)
- **Quick Action Controls**: Favorite removal and watch status buttons

### Collection Management

#### Adding Movies

Movies are added to your collection from:

- **Search Page**: Find specific titles and add them to favorites
- **Discover Page**: Browse trending and recommended movies
- **Related Content**: Discover movies through recommendations on other movie detail pages

#### Removing Movies

- Click the **star icon** next to any movie to remove it from your favorites
- Movies are immediately removed from your collection
- This action cannot be undone, but you can always re-add movies later

![Movies Remove Favorite Screenshot](../images/movies/movies_remove_favorite.png)

#### Adding to Your Watchlist

- Click the **watchlist icon** next to any movie to add it to your watchlist
- Only available for movies you haven't watched yet — the icon is disabled once a movie is marked watched or skipped

#### Watch Status Management

- Click the **watch status icon** to toggle between watched and unwatched
- Simple binary system: movies are either watched or not watched
- Status changes are instant and sync across all your devices

### Collection Statistics

The top toolbar displays the total count of movies matching your current filters, helping you track the size of your collection and filtered results.

## Movie Details Page

Clicking on any movie opens the comprehensive Movie Details page, providing in-depth information and management controls.

![Movies Movie Details Screenshot](../images/movies/movies_movie_details.png)

### Movie Information

The Movie Details page features a cinematic layout:

#### Visual Elements

- **Backdrop Image**: Large promotional image creating an immersive header
- **"On Your Services" Badge**: Appears in the top-right corner of the backdrop when the movie is available on one of the services you've selected as "mine" in [Preferences](manageAccount.md#preferences)
- **Movie Poster**: Official poster overlaid on the backdrop
- **Title Display**: Prominent movie title with year
- **Watch Status Control**: Large, prominent button for marking watched/unwatched

#### Movie Metadata

Comprehensive details including:

- **Release Information**: Release year
- **Runtime**: Movie length in hours and minutes format
- **Rating**: User rating from TMDB (out of 10)
- **MPA Rating**: Content rating (G, PG, PG-13, R, NC-17)

![Movies Movie Details Screenshot](../images/movies/movies_movie_details_banner.png)

## Movie Information

### Primary Information Section

The main information area provides:

#### Details Grid

- **Streaming Services**: Current availability across platforms, with clickable "Watch on [Service]" chips for services with a synced deep link — opens the movie's real page (or player, when available) on that service in a new tab. Services without a synced link yet, or ones not covered by this feature, only show up in the plain-text list
- **Director**: Key creative personnel
- **Production Companies**: Studios behind the film
- **Genres**: Category tags displayed as interactive chips
- **Financial Information**: Box office performance and production budget

![Movies Movie Details Info Screenshot](../images/movies/movies_movie_details_more.png)

### Watch Status Management

The main watch status button provides:

- **Large, Accessible Design**: Easy-to-use primary action
- **Status Indication**: Clear visual feedback of current watch state
- **Instant Updates**: Immediate status changes with loading feedback
- **Smart Labeling**: Button text changes based on current status ("Mark as Watched" or "Mark Unwatched")

### Recommend Button

![Movies Recommend Button Screenshot](../images/movies/movies_recommend.png)
![Movies Recommend Button Dialog Screenshot](../images/movies/movies_recommend_dialog.png)

Next to the Watch Status button, a **Recommend** button lets you share the movie with the KeepWatching community:

1. Click **Recommend**
2. Optionally write a personal message about why you recommend it
3. Optionally include your star rating
4. Click **Submit**

Your recommendation appears in the **Community** tab on the Home page for other users to discover.

### Watch Again (Rewatch)

![Movies Movie Details Watch Again Button Screenshot](../images/movies/movies_watchagain.png)

Once a movie is marked as **Watched**, a **Watch Again** button appears in the header. Clicking it:

1. Shows a confirmation dialog
2. Resets the movie's watch status so you can track a fresh viewing
3. Records the rewatch in your [Watch History](watchHistory.md) with a watch count greater than 1

### Copy or Move to Another Profile

![Movie Details Copy Button Screenshot](../images/movies/movies_movie_details_copy.png)

When the account has more than one profile, a **Copy/Move to Profile** button lets you transfer this movie's favorite, watch status, watch history, and rating/note to another profile:

1. Click **Copy/Move to Profile**
2. Choose the target profile
3. Choose **Copy** (keeps the movie on this profile too) or **Move** (removes it from this profile)
4. Confirm

**Copy** leaves this profile untouched. **Move** removes the movie's favorite, watch status, watch history, and rating/note from this profile — this can't be undone automatically, so it's best used for corrections rather than routine organizing. After a move, you're returned to the movies list since the movie is no longer part of this profile.

![Movie Details Copy Dialog Screenshot](../images/movies/movies_movie_details_copy_dialog.png)

## Ratings

### Your Rating & Notes

![Movies Movie Details Ratings Accordion Screenshot](../images/movies/movies_ratings.png)

Below the main movie details and above the tabs, a collapsible **Your Rating & Notes** section lets you leave a personal review:

- **Star Rating**: Rate the movie 1–5 stars
- **Notes**: Add optional private notes visible only to you
- **Save / Delete**: Save your rating or remove it entirely

Ratings are per profile, so different family members can each have independent ratings for the same movie.

## Movie Details Tabs

The Movie Details page includes tabbed navigation for different aspects of the movie:

### Cast Tab

![Movies Movie Details Cast Screenshot](../images/movies/movies_movie_details_cast.png)

The Cast tab displays the actors who appear in the movie:

- **Cast List**: All credited actors for the movie
- **Character Information**: Character names played by each actor
- **Profile Photos**: Actor head shots when available
- **Clickable Cards**: Click any cast member to view their [Person Details](personDetails.md) page
- **Additional Credits**: Explore what other shows and movies each actor has appeared in

### Related Content Tab

The Movie Details page includes a dedicated tab for content discovery:

![Movies Movie Details Related Screenshot](../images/movies/movies_movie_details_related.png)

#### Recommendation Types

1. **Recommended Movies**
   - Movies suggested based on your viewing history
   - Personalized recommendations using your movie preferences
   - Algorithm considers genres, directors, and actors you enjoy

2. **Similar Movies**
   - Movies with similar themes, genres, or characteristics
   - Films that share cast members, directors, or production teams
   - Movies with comparable plots or storytelling styles

#### Using Recommendations

- **Browse Suggestions**: Scroll through recommended and similar movies
- **Quick Preview**: View movie posters, titles, and basic information
- **Instant Add**: Click the favorite button to add movies directly to your collection, or the watchlist button to add straight to your watchlist — favoriting happens automatically first if the movie isn't already in your collection

### Discovery Workflow

1. **Start with Favorites**: Use movies you already love as discovery starting points
2. **Explore Recommendations**: Check both recommended and similar sections
3. **Cross-Reference Streaming**: Verify availability on your preferred platforms
4. **Build Your Queue**: Add interesting movies to your "Not Watched" collection

## Advanced Movie Management

### Viewing Planning

#### Creating Movie Queues

1. **Filter by "Not Watched"**: See your complete backlog
2. **Add Genre Filters**: Narrow down by mood or preference
3. **Check Streaming Availability**: Focus on currently accessible movies
4. **Bookmark Filtered Views**: Save specific combinations for easy access

#### Tracking Progress

- **Immediate Updates**: Mark movies as watched right after viewing
- **Historical Record**: Use "Watched" filter to review your movie history
- **Statistics Tracking**: Monitor your movie consumption through the statistics dashboard

### Platform Integration

#### Streaming Service Awareness

- **Current Availability**: See which services currently offer each movie
- **Platform Planning**: Filter by specific services for subscription optimization
- **Availability Changes**: Information updates as movies move between platforms

#### Multi-Platform Management

- **Service Comparison**: Compare availability across different platforms
- **Subscription Optimization**: See which services offer the most movies from your watchlist
- **Cost Planning**: Make informed decisions about streaming subscriptions

## Tips for Effective Movie Management

### Building Your Collection

1. **Start with Favorites**: Add movies you already love as a foundation
2. **Explore Recommendations**: Use the related content features to discover new films
3. **Genre Variety**: Don't limit yourself to one type of movie
4. **Balance New and Classic**: Mix recent releases with timeless classics

### Organizing Your Watchlist

1. **Regular Curation**: Periodically review and remove movies you're no longer interested in
2. **Priority System**: Keep your "Not Watched" list manageable and focused
3. **Mood Categories**: Use genre filters to match movies to your current preferences
4. **Platform Awareness**: Regularly check what's available on your active subscriptions

### Discovery Best Practices

1. **Follow Connections**: Use similar/recommended movies to explore new genres or directors
2. **Director/Actor Following**: Pay attention to recurring names in movies you enjoy
3. **Cross-Genre Exploration**: Occasionally venture outside your comfort zone
4. **Community Influence**: Consider adding highly-rated movies even if they're outside your usual preferences

The Movies workflow provides a streamlined but comprehensive approach to managing your film viewing experience, focusing on discovery, organization, and simple progress tracking without the complexity of episode management.
