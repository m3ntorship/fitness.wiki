Please follow these steps to onboard any new team member


## Tools/invitations
- [trello.com invitation](https://trello.com/b/TKhRDb56/fitness-project)
- github 
  - m3ntorship [organization invitation](https://github.com/orgs/m3ntorship/people)
  - fitness project [team invitation](https://github.com/orgs/m3ntorship/teams/fitness/members)
- Discord invitation _(Please contact one of the admins)_


## Enable feature branch deployment for this user
 _(temporary, we will automate this soon)_

- Create a [firebase hosting user site](https://console.firebase.google.com/u/0/project/m3ntorship-fitness/hosting/main)
- create custom domain on firebase `<lowercased_user_github_handler>`.fitness.m3ntorship.com
_please follow the naming convention `m3-fitness-<lowercased_user_github_handler>`_
- create two dns record with(`<lowercased_user_github_handler>`.fitness) as host, for example:
```
{
    "host": "nilegfx.fitness",
    "type": "A",
    "answer": "151.101.1.195",
    "ttl": 300
  },
  {
    "host": "nilegfx.fitness",
    "type": "A",
    "answer": "151.101.65.195",
    "ttl": 300
  }
```
- Add new hosting target for this user in [`.firebaserc file`](https://github.com/m3ntorship/fitness/blob/master/.firebaserc#L7) (target.hosting.<lowercased_user_github_handler>)
```json
"<lowercased_user_github_handler>": ["m3-fitness-<lowercased_user_github_handler>"]
```
- Add hosting configuration for this user in [firebase.json](https://github.com/m3ntorship/fitness/blob/master/firebase.json#L3) file
```json
{
      "target": "<user_github_handler>",
      "public": "docs",
      "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
      "rewrites": [
        {
          "source": "**",
          "destination": "/index.html"
        }
      ]
    }
```