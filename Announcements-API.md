# Announcements API Config

## Slack config
- Create a slack app
- Go to "Oauth and permissions" page
![image](https://user-images.githubusercontent.com/1689183/51790666-57c16000-214d-11e9-9ca1-78c396212769.png)
- Scroll down to "scopes" and make sure `channels:history` is included
![image](https://user-images.githubusercontent.com/1689183/51790671-67d93f80-214d-11e9-80e1-81ead286173e.png)
- Scroll up to "Oauth tokens & Redirect URLs" and click "install app" to install the app on the Treehacks workspace; then get the oauth access token.
![image](https://user-images.githubusercontent.com/1689183/51790680-77588880-214d-11e9-9fba-bc8bfef33fd3.png)

- Create a channel for live site announcements. Go to the channel in the slack website, then copy the channel ID from the URL:
![image](https://user-images.githubusercontent.com/1689183/51790619-a6bac580-214c-11e9-8fe2-510f81dc7c32.png)

- Set the following environment variables in Heroku and/or your `.env` file:
```
SLACK_OAUTH_ACCESS_TOKEN= ...
SLACK_ANNOUNCEMENTS_CHANNEL_ID= ...
```

- Then, go to the `/announcements` endpoint to view the announcements!

![image](https://user-images.githubusercontent.com/1689183/51790952-c227cf80-2150-11e9-9bd9-c93821b15c9c.png)