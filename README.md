# Blog system

A Next.js 15 application named `blog-system`. `package.json` lists the libraries for accounts, a MongoDB database, image uploads, and forms. The page in `src/app/page.tsx` is still the default Next.js starter screen. Those libraries are not imported by the app yet.

## What is included

- App Router files: `src/app/layout.tsx`, `src/app/page.tsx`, and `src/app/globals.css`
- Dependencies declared for a blog:
  - NextAuth and `@auth/mongodb-adapter`
  - MongoDB and Mongoose
  - Cloudinary
  - bcryptjs and jsonwebtoken
  - React Hook Form, Zod, Headless UI, Heroicons, and react-hot-toast
  - Tailwind Typography

## Stack

- Next.js 15.2 and React 19
- TypeScript
- Tailwind CSS 4

## Getting started

Use Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The starter page does not read environment variables. A database URL and auth secrets matter once NextAuth, Mongoose, or Cloudinary are used in the app.
