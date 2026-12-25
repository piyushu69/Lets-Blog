# Let’s Blog

[Piyush Upadhyay](https://github.com/piyushu69) · Angular · TypeScript

I used this Angular exercise to explore how the same post moves between a list, an editor and a detail page. The [router](src/app/app-routing.module.ts) passes an index to `view/:i` and `edit/:i`. The [shared service](src/app/information.service.ts) holds an array in memory.

## Run locally

Use a Node.js version compatible with Angular CLI 15.1. From the project root, run `npm ci` and then `npm start`. Open [localhost:4200](http://localhost:4200).

## Walk through a post

1. Open the create page and add a sample post.
2. Go to the management page and open the post in the editor.
3. Compare the entry in the list with the detail view. Refresh the page to check what survives a reload.

The service itself has no persistent storage. An array index can also start pointing to a different post after a deletion.

Run `npm test` for the Karma test runner or `npm run build` to compile the application.
