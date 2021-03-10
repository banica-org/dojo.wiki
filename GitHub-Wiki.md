# GitHub
## Quick setup:
In codeexecution/../application.properties set:

git.user= your_github_username

git.tokenCreateRepo= your_personal_access_token
## GitHub API Used:
https://github-api.kohsuke.org/
## Endpoints:
<details>
  <summary>
  Returns the repository URL of the specified user. If the repository does not exist it creates a private one with the user assigned as collaborator.

` GET /repo`

  </summary>

**Params:**

```
{ 
	username: string
}
```

**Result:**

```
URL: string

```

</details>

<details>
  <summary>
  In development, returns boolean.

` POST /pushEvent`

  </summary>

**Params:**

```
{ 
username: string
}
```

**Result:**

```
True/False

```

</details>

