# Passport Design

This is a design system that utilizes Sass and configurations from some of my favorite [CSS libraries](src/lib).

**This software is distributed "as is" and can change without warning.**

## Usage

Use Node.js 20.19+ on the Node 20 line, or Node.js 22.12 or newer. Install the locked dependencies with `npm ci`.

The repo already contains the files you need to get started using Sass. But if you want to generate new Tailwind configuration files, you can run

```bash
npm run parse
```

`index.html` contains a dummy HTML file that is linked to the stylesheet produced by the Sass. You can start the Vite preview server with

```bash
npm run dev
```
