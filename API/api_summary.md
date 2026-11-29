# API Integration Summary

## 1. GitHub REST API

- **Endpoint:** https://api.github.com/users/GhostICY22
- **Tool used:** `curl`
- **JSON processing:** `jq`

### Extracted Profile Information

- Username: GhostICY22
- Name: harsh kumar
- Bio: B.Tech CSE Student | K.R. Mangalam University | Python | Linux | Git
- Public Repositories: 4
- Followers: 0
- Following: 0

The extracted information is stored in `github_profile.json`.

### jq Filter Explanation

The following jq filter was used to extract selected fields:

`{name: .name, repos: .public_repos, followers: .followers, joined: .created_at}`

- `.` represents the complete JSON object.
- `.name` extracts the user's name.
- `.public_repos` extracts the number of public repositories.
- `.followers` extracts the follower count.
- `.created_at` extracts the account creation date.
- The labels (`name`, `repos`, `followers`, `joined`) define the keys in the output object.

## 2. JSONPlaceholder API

- **Endpoint:** https://jsonplaceholder.typicode.com/posts
- **Tool used:** `curl`
- **JSON processing:** `jq`

### Results

- Total posts retrieved: 100
- Data format: JSON
- Each post contains `userId`, `id`, `title`, and `body`.

The complete response is stored in `sample_posts.json`, and the total post count is stored in `posts_count.txt`.

## 3. What Is a REST API?

A REST API (Representational State Transfer Application Programming Interface) allows applications to communicate and exchange data over HTTP. It uses standard HTTP methods and commonly transfers data in JSON format.

## 4. HTTP Status Codes

- **200 OK:** The request was successful, and the server returned the requested data.
- **404 Not Found:** The requested resource or endpoint could not be found on the server.

## 5. Conclusion

Successfully accessed the GitHub and JSONPlaceholder REST APIs using `curl`, processed JSON responses using `jq`, extracted useful information, and saved the results locally.
