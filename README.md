# React + Vite Starter

![React](https://img.shields.io/badge/React-BBFF39?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-151815?style=flat-square) ![Vite](https://img.shields.io/badge/Vite-151815?style=flat-square) ![Starter project](https://img.shields.io/badge/Starter%20project-151815?style=flat-square)

A minimal React and TypeScript starter with a stateful counter and Vite hot module replacement.

[**Live preview ↗**](https://mohitdevbd.github.io/mohitdevbd/react-vite-starter/) &nbsp; · &nbsp; [**Case study**](https://mohitdevbd.github.io/mohitdevbd/react-vite-starter/case/) &nbsp; · &nbsp; [All projects](https://mohitdevbd.github.io/mohitdevbd/)

[![React + Vite Starter — desktop and mobile screenshots](https://raw.githubusercontent.com/mohitdevbd/mohitdevbd/47fb55887fa94fe7d5e511b644cbcfc7dd968c1a/docs/screens/react-vite-starter.jpg)](https://mohitdevbd.github.io/mohitdevbd/react-vite-starter/)

## Case study · Checking a React development setup

**The challenge**  
Before adding application features, a developer needs a quick way to confirm that rendering, state updates and the build pipeline work together.

**Design decisions**  
I kept the entry point and counter component small so an interaction can be traced from a button click to the rendered value.

**What you can verify**  
Click the counter twice in the hosted build and check for a value of 2. To test hot module replacement, run the development server locally and edit the heading.

## Test the development loop

1. Click the counter a few times to change the component state.
2. Edit the heading in `src/App.tsx` and save while the development server is running.
3. Watch the heading update in the browser and check whether the counter retains its value.

> [!NOTE]
> The starter keeps the example small. Replace the counter in `App.tsx` with your first feature. No backend or API key is required.

## Run locally

Use Node.js 22.13+ or 24 and npm. From the repository root, run

```bash
npm ci --legacy-peer-deps
npm run dev
```

Open the URL printed in the terminal. Run `npm run build` to create a production build.

## Explore the code

- [React entry point](./src/main.tsx)
- [Counter component](./src/App.tsx)

---

[More projects by Mohit](https://github.com/mohitdevbd?tab=repositories)
