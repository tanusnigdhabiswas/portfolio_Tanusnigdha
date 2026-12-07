# Publish this portfolio with GitHub Pages

This is a static website. You can publish it directly from a GitHub repository without installing a framework or running a build command.

## 1. Create your website repository

1. Sign in to [GitHub](https://github.com).
2. Select **New repository**.
3. For a personal homepage, name the repository exactly `YOUR-GITHUB-USERNAME.github.io` (replace the placeholder with your actual GitHub username).
4. Choose **Public** if you use GitHub Free, and optionally enable **Add a README**.
5. Create the repository.

With that repository name, the website address will be `https://YOUR-GITHUB-USERNAME.github.io/`.

You can also use a normal repository name such as `portfolio`; the site address will then be `https://YOUR-GITHUB-USERNAME.github.io/portfolio/`.

## 2. Upload the website files

1. Extract the latest dark portfolio ZIP you downloaded from this chat.
2. Open the extracted folder. You should see `index.html`, `profile-photo.webp`, `README.md`, `GITHUB_PAGES_GUIDE.md` and `UPDATE_GUIDE.md`.
3. Open your new GitHub repository in the browser.
4. Choose **Add file → Upload files**.
5. Upload `index.html` and `profile-photo.webp` to the repository's top level (root). You may also upload `README.md` and `GITHUB_PAGES_GUIDE.md`.
6. Do not upload only the ZIP file. GitHub Pages needs `index.html` and `profile-photo.webp` as separate files in the repository root.
7. Enter a commit message such as `Add personal portfolio website`, then select **Commit changes**.

## 3. Turn on GitHub Pages

1. In the repository, open **Settings**.
2. In the sidebar, select **Pages** (under **Code and automation**).
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, select `main` and folder `/(root)`.
5. Select **Save**.
6. Return to **Settings → Pages** and use **Visit site** when the deployment is ready.

The first deployment can take several minutes. GitHub says changes can take up to 10 minutes to appear after a push.

## 4. Update the site later

1. Edit `index.html` on your computer and save it.
2. If you changed the photo, replace `profile-photo.webp` too, keeping the same filename.
3. In the GitHub repository, choose **Add file → Upload files** and upload the changed file(s), replacing the existing versions.
4. Commit the changes. GitHub Pages will publish the update from the configured branch.

## 5. Important checks

- `index.html` and `profile-photo.webp` must stay together in the publishing folder.
- The repository should contain the files at the top level if Pages is set to `main` + `/(root)`.
- Check the site on both a phone and a desktop browser after publishing.
- If the page is blank or the image is missing, check filenames and capitalization. `profile-photo.webp` must match the image filename used in the HTML exactly.
- A public Pages website makes the published repository contents and the website accessible to visitors. Only publish contact information you are comfortable sharing.

## Official GitHub documentation

- [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [Uploading files to a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
