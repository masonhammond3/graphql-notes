# Fragments
```graphql
fragment UserFields on User { id name }
query { me { ...UserFields } }
