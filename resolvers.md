# Resolvers
```javascript
const resolvers = {
  Query: { users: () => db.users.find() }
};
