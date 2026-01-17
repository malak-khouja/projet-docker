# Hello Docker (React)

A simple React app bootstrapped with Create React App and configured to run inside a Docker container (Node 18, `npm start`).

## Prerequisites

- Node.js 18+ and npm
- Docker Desktop (Windows/macOS) or Docker Engine (Linux)

## Quick Start (Local)

```powershell
cd hello_docker
npm install
npm start
```

- App runs at http://localhost:3000

## Run with Docker

Build the image:

```powershell
docker build -t hello-docker .
```

Run the container:

```powershell
docker run --name hello-docker -p 3000:3000 hello-docker
```

- App is available at http://localhost:3000
- Stop and remove when done:

```powershell
docker stop hello-docker
docker rm hello-docker
```

### Optional: Live reload inside Docker (dev)

If you want hot reload while developing inside Docker, you can mount your source directory and enable polling:

```powershell
docker run --name hello-docker -p 3000:3000 \
  -v ${PWD}:/app -v /app/node_modules \
  -e CHOKIDAR_USEPOLLING=true \
  hello-docker
```

Note: `${PWD}` works in PowerShell; if you encounter issues, replace it with the absolute path to the `hello_docker` folder.

## Available Scripts

- `npm start`: Start dev server at port 3000.
- `npm test`: Run tests in watch mode.
- `npm run build`: Create production build in `build/`.

## Project Structure

```
hello_docker/
  Dockerfile
  package.json
  public/
    index.html
    manifest.json
    robots.txt
  src/
    App.css
    App.js
    App.test.js
    index.css
    index.js
    reportWebVitals.js
    setupTests.js
    img/
```

## Dockerfile Overview

- Uses `node:18`
- Installs dependencies, copies source, exposes port 3000
- Starts the app with `npm start` (development server)

For a production image, consider a multi-stage build (`npm run build`) and serve the `build/` output with a lightweight web server like Nginx.

## Troubleshooting

- Port 3000 already in use: stop the other service or change the port.
- Docker Desktop not running: start Docker before building/running.
- File changes not detected in Docker: use the volume mount + `CHOKIDAR_USEPOLLING=true` shown above.

---

Built with Create React App and Docker.
# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
