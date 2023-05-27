You will need to create an account with [anaconda.org](https://anaconda.org), which will automatically create a personal channel for you.

Once you have a channel set up, you need to create an access token that GitHub Actions can use to upload packages to your channel.  

1. Go to your profile settings at anaconda.org

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/settings.png)

2. And go to the Access page

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/access.png)

3. Here you can create a new token.  Enable "Allow all operations" and choose an informative name and an expiration date that is sufficiently far in the future.

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/new_token.png)

4. You can then view the secret, after which you will prompted to enter your password to see it.

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/view_token.png)

5. Copy the secret and then go to your fork of this repository and go to "Settings"

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/repo_settings.png)

6. From here go to the Actions section of "Secrets and variables" 

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/add_secrets.png)

7. And create a new repository secret

![](https://github.com/danielnachun/recipe_staging/blob/main/.resources/new_secret1.png)

8. The secret must be called `ANACONDA_API_TOKEN`, and you can paste the secret you copied before into here.