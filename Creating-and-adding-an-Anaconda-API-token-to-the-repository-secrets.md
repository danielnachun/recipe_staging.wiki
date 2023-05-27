You will need to create an account with [anaconda.org](https://anaconda.org), which will automatically create a personal channel for you.

Once you have a channel set up, you need to create an access token that GitHub Actions can use to upload packages to your channel.  

1. Go to your profile settings at anaconda.org

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/settings.png" width="150" height="300"> 

2. And go to the Access page

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/access.png" width="250" height="300">

3. Here you can create a new token.  Enable "Allow all operations" and choose an informative name and an expiration date that is sufficiently far in the future.

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/new_token.png" width="400" height="400">

4. You can then view the secret, after which you will prompted to enter your password to see it.

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/view_token.png" width="750" height="50">

5. Copy the secret and then go to your fork of this repository and go to "Settings"

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/repo_settings.png" width="1100" height="50">

6. From here go to the Actions section of "Secrets and variables" 

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/add_secrets.png" width="400" height="300">

7. And create a new repository secret

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/new_secret1.png" width="600" height="50">

8. The secret must be called `ANACONDA_API_TOKEN`, and you can paste the secret you copied before into here.

<img src="https://github.com/danielnachun/recipe_staging/blob/main/.resources/new_secret2.png" width="600" height="300">