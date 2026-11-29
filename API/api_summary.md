# API Integration Summary

## 1. GitHub REST API

- Endpoint: https://api.github.com/users/GhostICY22
- Tool used: curl
- JSON processing: jq

### Extracted Profile Information

- Username: GhostICY22
- Name: harsh kumar
- Bio: B.Tech CSE Student | K.R. Mangalam University | Python | Linux | Git
- Public Repositories: 4
- Followers: 0
- Following: 0

The extracted information is stored in `github_profile.json`.

## 2. JSONPlaceholder API

- Endpoint: https://jsonplaceholder.typicode.com/posts
- Tool used: curl
- JSON processing: jq

### Results

- Total posts retrieved: 100
- Data format: JSON
- Each post contains userId, id, title and body.

The total post count is stored in `posts_count.txt`.

## 3. Conclusion

Successfully accessed two REST APIs using curl, processed JSON responses using jq, and saved the extracted information locally.
