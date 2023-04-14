# Setting up environment variables for Spotify
If you would like to enable the `/spotify` endpoint, you'll have to do some steps to set it up.

## Steps
### Run the Spotify setup command
After cloning the repository, you can execute the `npm run spotify` command to get a step-by-step
guide for getting a Spotify refresh token.

### Configure the environment variables
Once you've completed the Spotify setup, you can configure the environment variables as such:
```
SPOTIFY_REFRESH_TOKEN=your_refresh_token
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_client_secret
```
Restart the API if it's already running, and the `/spotify` endpoint should be available!