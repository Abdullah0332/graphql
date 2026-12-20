# GraphQL Users

A GraphQL example with an Express server and a React client. The client lists users and adds new ones through a query and a mutation.

## Features

- `getAllUsers` query and `createUser` mutation
- GraphiQL interface at `/graphql`
- User list page (`/`) and create user form (`/create-user`)
- Generated sample users in a JSON file, so no database is needed

## Built with

- Client: React (Create React App), Apollo Client, Material UI, React Router
- Server: Node.js, Express, express-graphql, graphql, cors, nodemon

## Project structure

```
server/
  index.js             Express app with the /graphql endpoint
  Schema/              query, mutation and User type
  MOCK_DATA.json       sample users
client/src/
  App.js               Apollo Client setup and routes
  components/          GetUsers and Form
  graphql/             query and mutation documents
```

## Getting started

Start the server:

```bash
cd server
npm install
npm start
```

In a second terminal, start the client:

```bash
cd client
npm install
npm start
```

The server uses port 9000 and the client uses http://localhost:3000. Both the port and the server address are set in the code.

## Status and limitations

- Learning project from 2021. It uses older library versions and is not actively developed.
- New users are kept in memory and are lost when the server restarts.
- Passwords are stored as plain text and returned by the query. Do not enter real ones.
- `client/src/components/BookList.js` is unused and imports files that are not in the repository.
- The build tooling (`react-scripts`) predates current Node.js releases, so an older Node.js version may be needed.
