# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Define Data Schemas and Types**
  Create TypeScript interfaces and Zod schemas for the core data models: `Video`, `Bookmark`, and `Tag`. Ensure strict typing for the LocalStorage data structure to prevent data corruption.

- [ ] ⏳ **Implement LocalStorage Repository**
  Create a utility service `storage.ts` that handles reading and writing to `window.localStorage`. It should include methods for `getAllVideos`, `saveVideo`, `addBookmark`, `deleteVideo`, and handle JSON serialization/parsing safely.

- [ ] ⏳ **Create App Layout and Navigation**
  Implement the main application shell using shadcn/ui components. Include a Sidebar for navigation (Library, Tags) and a Header. Set up the routing structure (Home/Library view vs. Video Detail view).

## Phase 2

- [ ] ⏳ **Implement YouTube URL Parser Utility**
  Create a utility function that accepts various YouTube URL formats (shortened, standard, with/without timestamp) and extracts the `videoId` and initial `timestamp` (if present).

- [ ] ⏳ **Create Add Video Component**
  Build a UI component that accepts a YouTube URL. Use the parser from task-4 to validate the link. On submission, fetch basic metadata (or use a placeholder title if API key is skipped) and save the initial Video entry to LocalStorage.

- [ ] ⏳ **Integrate YouTube Player Component**
  Implement a wrapper around `react-youtube` or the native Iframe API. The component should accept a `videoId` and expose a `ref` or method to programmatically `seekTo` specific timestamps.

- [ ] ⏳ **Build Video Detail View**
  Create the main playback page. It should display the Player Component (Task 6) on one side (or top) and a list of bookmarks on the other. It needs to load the video data from LocalStorage based on the route ID.

- [ ] ⏳ **Implement Bookmark Creation Form**
  Add a form in the Video Detail View to create a new bookmark. It should auto-populate the timestamp from the current player time (using the player reference) and allow the user to type a note.

- [ ] ⏳ **Implement Bookmark Seeking Logic**
  Connect the bookmark list items to the player. Clicking a bookmark should trigger the player to seek to that specific timestamp.

## Phase 3

- [ ] ⏳ **Build Library Dashboard**
  Create the home view that displays a grid of saved videos. Each card should show the video thumbnail (using `img.youtube.com/vi/{id}/hqdefault.jpg`), title, and bookmark count.

- [ ] ⏳ **Implement Tagging System**
  Update the Add Video and Bookmark forms to support adding tags. Update the Data Schema and Storage logic to handle tag persistence and retrieval.

- [ ] ⏳ **Add Search and Filter**
  Implement a search bar in the Library Dashboard to filter videos by title or tag. Add a filter dropdown for selecting specific tags.

## Phase 4

- [ ] ⏳ **UI Polish and Empty States**
  Improve the visual design using shadcn cards and typography. Add helpful empty states for the Library (when no videos exist) and Bookmark list.

- [ ] ⏳ **Data Export/Import**
  Add a settings area to export all LocalStorage data as a JSON file and import it back. This provides a backup mechanism for the user.

---

_Last updated by dev0 automation_
