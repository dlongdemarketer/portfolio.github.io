# Portfolio website

This repository holds a one-page portfolio. Everything is in `index.html`. Uploaded photos and videos are saved in the `media` folder.

Replace `USERNAME` below with your GitHub username, in lowercase.

## Set up the website

1. Sign up at github.com with a personal email and verify the email address.
2. Click **+**, then **New repository**. Name it `USERNAME.github.io`, set it to **Public**, turn **Add README** on, and create it.
3. Click **Add file**, then **Upload files**. Add `index.html` and this `README.md`, then click **Commit changes**.
4. Open **Settings**, then **Pages**. Under **Source** choose **Deploy from a branch**. Under **Branch** choose `main` and `/ (root)`, then click **Save**.
5. Wait up to 10 minutes and open `https://USERNAME.github.io`.

## Create the editing key (a token)

1. Click your profile picture, then **Settings**, **Developer settings**, **Personal access tokens**, **Fine-grained tokens**, **Generate new token**.
2. Name it `Portfolio editor` and choose an expiration date.
3. Under **Repository access**, choose **Only select repositories** and pick `USERNAME.github.io`.
4. Under **Permissions**, find the repository permission **Contents** and set it to **Read and write**.
5. Click **Generate token**, copy it, and keep it in a password manager.

The token works like a password. Never put it in this repository, an email or a chat. If it leaks, delete it on the same GitHub page and create a new one.

## Edit the website

1. Open `https://USERNAME.github.io/#edit`.
2. Enter the repository as `USERNAME/USERNAME.github.io`, paste the token, and sign in. Choose **Stay signed in** only on your own device.
3. Use **Content** to change words, photos, videos and links. Use **Design** to change how things look. Then click **Save**.
4. The public page can take up to 10 minutes to show the change. The editor always opens the newest saved version.

Make several changes, then save once. GitHub Pages has a soft limit of 10 updates an hour.

## Change the design

1. Click **Design** in the bottom bar, then click any box.
2. Drag **Move** to position it, or drag an image directly. Drag the small squares to resize. Hold Alt while moving to turn off snapping.
3. Use the style bar for font, size, bold, italic, underline, colours, alignment, spacing and corners.
4. To style only some words, select them first.
5. **Select group** picks the larger box around the current one. **Reset box** returns a box to its original look.
6. **Desktop** and **Phone** keep separate positions, sizes, text sizes and alignment. Fonts, bold, italic and colours are shared.

## Add your own boxes

1. Scroll to the part of the page where you want the box.
2. In **Design**, click **Add box** and choose **Text**, **Photo** or **Video**.
3. Drag it into place and resize it. If it covers other content, make room by selecting the section and dragging its bottom edge down.
4. Use **Replace or link** to change a photo or video or link it to a post. Use **Duplicate** or **Delete box** as needed.
5. Click **Phone** to check it there. On phones, added boxes sit at the end of their section until you move them.

## Install a new version of index.html

1. Save and close the editor, then upload the new `index.html` over the old one.
2. Wait up to 10 minutes and open the `#edit` address. The editor finds your earlier content in the repository history.
3. Check it and click **Save**. Until you save, visitors see the starter content.

## Good to know

- Videos must be MP4 or WebM, up to 25 MB each. The whole site can be up to 1 GB.
- The repository is public. Older versions, including photos you removed, stay in its history.
- To undo a bad save, open `index.html` on GitHub, click **History**, open an older version, download it and upload it again.
- When the token expires, create a new one. The website stays online in the meantime.
- For your own domain, open **Settings**, then **Pages**, then **Custom domain**. On your own domain, type the repository name yourself when you sign in to edit.
