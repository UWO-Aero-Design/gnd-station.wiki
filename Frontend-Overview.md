The frontend is written in HTML,CSS,and Javscript with the Vue framework. Frontend end stuff is contained in the frontend folder with the docker file in the Docker->Frontend folder. We have a package.json in the root of the frontend folder so if you're not using Docker you can just `npm install` in the root directory.

Since the frontend uses Vue most of the code will be in components (located in the components folder under src). We're planning on making each major feature its own component (potentially with sub components if needed). To make a component just create a new Vue component file in the components folder (within its own folder if you need more than one component). These components can then be linked in the sidebar menu by putting it inside the menu array in the Sidebar component. 

Feel free to install any npm packages you might need, just remember to save them to the package.json with the `--save` option if you don't have npm 5.0.0 or higher. Bootstrap is also installed so feel free to use that too. Might also consider adding sass later on.

If you haven't used Vue before the documentation is [here](https://vuejs.org/v2/guide/).