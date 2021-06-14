There are a couple rules when it comes to contributing to the wiki which are stated below.

* Branches should be named under kebab-case
    * Example: `add-example-image`.
* Files should be named under snake case.
    * Example: `example_file.png`
* Images should be referenced from its raw reference on the main branch.
    * Example: `https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/main/assets/logo.png`

## Adding Images to the Repository
Below is an example of adding images to the repository.

```
# Ensure your local main branch is up-to-date with the repository.
git checkout main
git pull

# Checkout to the branch you want.
git checkout -b add-example-image

# Add "example_image.png" to the assets folder (make sure it's using the correct naming convention!).

# Stage the added files.
git add assets/example_file.png

# Commit the staged files.
git commit -m "Add example image"

# Push the commit to the repository.
git push -u origin add-example-image

# Create a pull request that merges "add-example-image" into "main".
# Wait for someone else to review / merge the branch in.

# Reference the image in the wiki.
![Example Image](https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/main/assets/example_image.png)
```