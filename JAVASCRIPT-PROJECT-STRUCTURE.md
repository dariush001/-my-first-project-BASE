

# JavaScript Project Structure

## 1. Why Project Structure Matters

A good project structure makes code easier to understand, maintain, and expand.

## 2. Example Folder Structure

```text
my-project/
├── index.html
├── package.json
├── README.md
├── src/
│   ├── app.js
│   ├── styles/
│   │   └── main.css
│   ├── components/
│   │   └── header.js
│   └── utils/
│       └── helpers.js
└── assets/
    └── images/
```

## 3. Organizing Code

- Keep application logic inside `src/`.
- Store reusable functions inside `utils/`.
- Keep styles organized in a separate folder.
- Store images and other static files inside `assets/`.
- Use meaningful file and folder names.

## 4. The README File

A README explains what a project does and how to use it.

A useful README often includes:

- Project description
- Installation instructions
- Usage examples
- Technologies used
- Contribution guidelines

## 5. Using Git

Git helps track changes and collaborate with other developers.

```bash
git status
git add .
git commit -m "Organize project structure"
```

## 6. Practice

Create a simple JavaScript project with separate folders for components, styles, and utility functions. Add a README explaining the project.

