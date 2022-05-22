Here is an example of how are the libraries integrated into glub. For the demonstration library `glfw` will be used.

1. Create folder with a library name (glfw) in `(data/)[https://github.com/drgy/glub/tree/main/data]`
2. Create file `meta.json` in the folder `data/glfw/`
3. Fill in following data in the `meta.json`:

```json
{
	"category": "Utility",
	"repo": "glfw",
	"owner": "glfw",
	"url": "https://www.glfw.org/"
}
```

Categories enable to group the libraries by functionality, because of the low number of integrated libraries, there are only few categories, if the library does not fit any, create a new one simply by entering it into the `category` field. `repo` and `owner` refer to the owner and name of the library's repository on GitHub. This can be determined from the URL of the repository: `https://github.com/[owner]/[repo]`. And finally `url` refers to an official website of the library. If a library does not have a separate website, URL to the GitHub repository is sufficient.

4. Create a `0.0.0` folder in `data/glfw/`. This is where the code snippets for keyword substitution will be located.
5. Try generating an OpenGL project with the integrated library, compiling it and executing it.
6. Submit a pull request.