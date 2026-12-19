# To-Do List

A browser-based task list built with HTML, CSS and JavaScript. Tasks are saved in local storage so you can return to them in the same browser.

## Run locally

The script needs the task list elements to be available when it starts. In [todo.html](todo.html), add `defer` to the existing script tag in the page header.

```html
<script src="todo.js" defer></script>
```

Open `todo.html` in your browser. No build step is required.

## Try it out

- Add a few tasks and edit a description.
- Mark one task as complete and switch between the active and completed views.
- Refresh the page to check that your tasks are still there.
- Use **Clear completed** to remove finished tasks.

[The JavaScript file](todo.js) handles updates, filtering and saving the list under the `todos` key in local storage.
