# Truecaller Clone

Caller-ID app in React Native (Expo) + TypeScript with its own NestJS + PostgreSQL backend. The web build signs in with any number (no SMS on web) and looks numbers up on the live API.

**Live:** https://aayushchouhan-projects.vercel.app/p/truecaller/

## Tech

React, Expo, React Native, TypeScript, Zustand, Prisma, Axios, Redis

## Run locally

```bash
npm install
npm run dev
```

Copy `.env.example` to `.env` and fill in the values first.

## Structure

- `scripts/`
- `truecaller-backend/`
- `truecaller-clone/`
