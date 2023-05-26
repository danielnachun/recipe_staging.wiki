You will need to create an account with [anaconda.org](https://anaconda.org), which will automatically create a personal channel for you.

Once you have a channel set up, you need to create an access token that GitHub Actions can use to upload packages to your channel.  

Go to your profile settings

And go to the Access page

Here you can create a new token.  Enable "Allow all operations" and choose an informative name and an expiration date that is sufficiently far in the future.

You can then view the secret, after which you will prompted to enter your password to see it.

Copy the secret and then go to your fork and go to "Settings"

From here go to the Actions section of "Secrets and variables" 

And create a new repository secret

The secret must be called `ANACONDA_API_TOKEN`, and you can paste the secret you copied before into here.