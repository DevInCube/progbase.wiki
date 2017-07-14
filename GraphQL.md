## Встановлення

Встановити пакети:

```
npm install graphql graphql-tools graphql-server-express -S
```

## Базова схема

Створити 3 основні файли:

1. `graphql-schema.js` - тут описується схема даних GraphQL
1. `graphql-resolvers.js` - тут описується логіка для отримання у відповідь на запит відповідно до схеми
1. `app.js` - тут реалізується web-сервер

Нехай потрібно розкрити у API два типи даних: Курси і Модулі. Кожен курс може мати список Модулів, кожен Модуль має посилання на свій Курс. API дозволяє запитувати список Курсів або список Модулів:

```js
// import graphql-tools
const graphql_tools = require('graphql-tools');

// we’ll define our resolver functions in the next section
const resolvers = require('./graphql-resolvers');

// Simple Movie schema
const typeDefs = `
type Course {
  id: String!,
  name: String!,
  description: String,
  modules: [Module]
}

type Module {
  id: String!
  name: String!
  description: String,
  semester: Int!
  credits: Int,
  course: Course
}

type Query {
  courses: [Course]
  modules: [Module]
}
`;

module.exports = graphql_tools.makeExecutableSchema({
  typeDefs: typeDefs,
  resolvers,
});
```

Описуємо логіку отримання даних:

```js
const progbase = require('./../modules/progbase');

const resolveFunctions = {
  Query: {
	courses() {
	  return Promise.resolve(progbase.getPublishedCourses());
	},
    modules() {
      return Promise.resolve(progbase.getPublishedModules());
    },
  },
  Course: {
	modules(course) {
		return Promise.resolve(progbase.getPublishedModules().filter(x => x.course === course.id));
	}
  },
  Module: {
    course(m) {
		return Promise.resolve(progbase.getPublishedCourses().find(x => x.id === m.course));
	}
  },
};

module.exports = resolveFunctions;
```

Створюєм сервер:

```js
const gqlse = require('graphql-server-express');
const schema = require('./modules/graphql-schema');

app.use('/graphql', bodyParser.json(), gqlse.graphqlExpress({
  schema,
  context: {},
}));

app.use('/graphiql', gqlse.graphiqlExpress({
  endpointURL: '/graphql'
}));
```

## Авторизація

Резолвери можуть приймати третім параметром контекст - довільний об'єкт, який можна налаштувати при визначенні точки доступу до GraphQL:

```js
app.use('/graphql',
	auth.checkGraphQLBasicAuth,  // якщо присутня базова авторизація, додасть поле user до req
	bodyParser.json(),
	gqlse.graphqlExpress(req => ({
		schema,
		context: { user: req.user },
	})));
```

Новий тип, що потребує авторизації:

```
type User {
  username: String!,
  fullname: String
}
```

Резолвер:

```js
const resolveFunctions = {
    Query: {
	user(_, __, ctx) {
		return ctx.user 
                    ? Promise.resolve(ctx.user) 
                    : Promise.reject({"message": "Requires authentication"});
	},
      //...
    }
    // ...
}
```

Для виконання авторизованого запиту можна використати __Postman__ та виконати запит:

```
http://localhost:3000/graphql?query={user{username,fullname}}
```

## Документування схеми

Схеми підтримують синтаксис документування типів та окремих полів

```
# describes the registered user
type User {
  # unique username 
  username: String!,
  # user name and surname
  fullname: String
}
```

## Опис типу-перечислення у схемі

```
enum UserRole {
  guest
  student
  assistant
  teacher
}
```

## Винесення схеми у окремий файл

```js
const fs = require('fs');
// import graphql-tools
const graphql_tools = require('graphql-tools');
// we’ll define our resolver functions in the next section
const resolvers = require('./graphql-resolvers');

const typeDefs = fs.readFileSync('./schema.gql').toString();

module.exports = graphql_tools.makeExecutableSchema({
  typeDefs: typeDefs,
  resolvers,
});
```

Файл схеми (`schema.gql`, для підсвітки синтаксису у VSCode можна встановити відповідне розширення): 

```gql
enum UserRole {
  guest
  student
  assistant
  teacher
}

# describes the registered user
type User {
  # unique username 
  username: String!
  role: UserRole!
  # user name and surname
  fullname: String
  email: String
  student_id: Int
  group: Group
  commits: [Commit]
}

type Group {
	id: String!
	name: String!
}

type Commit {
	user: User
	module: Module
	task: String!
	updtime: String!
	checktime: String
	score: Float
	comment: String
}

# educational course
type Course {
  id: String!
  name: String!
  # custom course description
  description: String
  # course credit modules
  modules: [Module]
}

# course credit module within one semester
type Module {
  id: String!
  name: String!
  # custom module description
  description: String
  semester: Int!
  # number of module credits
  credits: Int
  course: Course
}

type Query {
  user: User
  courses: [Course]
  modules: [Module]
  groups: [Group]
  group(id: String!): Group
}
```