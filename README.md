---
difficulty: 1
chapter: "Chapter 8: React Router"
training: true
tags: react
---

# Add Dedicated Movie Pages

## Challenge Description

Time to expand your Movie Rating App with dedicated movie pages! 🎬 You'll be implementing client-side routing using React Router to create a more immersive movie browsing experience. This challenge focuses on React Router configuration, dynamic routing, and component reusability.

Your task is to use React Router to display the current app on the homepage but also allow linking to detailed info pages for individual movies.

> 💡 Hint: We've already installed React Router in the boilerplate code.

The movies list has been moved to `/pages/HomePage.jsx`, and the `movies-service.js` has been updated with a `getMovie` function. The relevant components from `MovieItem.jsx` have been extracted into separate files for reuse in the new detail view: `MovieRatingDisplay.jsx`, `MovieImage.jsx`, and `Tag.jsx`.

## Requirements

- Configure React Router in `App.jsx` to handle client-side routing
- Show the movie list `HomePage.jsx` on the homepage `/`
- Show individual movie details `MovieDetailPage.jsx` on `/movie/:id` pages
- Display the correct movie information based on the URL
- Add clickable links from each movie on the homepage to its detail page
- Add a link to navigate back to the homepage from the movie detail page

> 💡 HINT: Use the existing `useFetch` hook to fetch movie data on the detail page and create UI to display it
>
> 💡 HINT: Extract components from `MovieItem.jsx` into separate files if you want to reuse them in the new detail view
>
> 💡 HINT: Navigation should not cause full page reloads (you should not see the favicon spinning in the browser tab). If you're getting full page reloads, it means you're not using the client-side routing of React Router.
>
> 💡 HINT: Use the `Skeleton` component in `components/ui/` to create consistent loading states without duplicating code

Editing a movie on the homepage won't persist when navigating to its detail page since each page fetches data independently - this is expected behavior for this exercise. In a real application, you would typically share state across routes with React Context or a state management library like [TanStack Query](https://tanstack.com/query/latest), or/and persist changes to a database.

## Other Considerations

- TailwindCSS is preinstalled with the default config. It might be helpful for you, if you want to have some styles. (Not obligatory)
- 👀 Don't peek at the solution until you've solved the exercise yourself or exhausted your resources. Challenging yourself will best prepare you for the exam.

## Example of Finished App

This is an example of what the functionality should look like for the completed exercise. If you'd like to mimic this style, feel free to do so, but it is not required.

![Screenshot of the finished app](https://api.certificates.dev/repositories/assets/UmVhY3QtQ2VydGlmaWNhdGlvbi9sMi10cmFpbmluZy1jb2RlLWNoYWxsZW5nZS1jaGFwdGVyLTgvc2NyZWVuc2hvdC5naWY=)
"# Varnam-Movie-Site" 
