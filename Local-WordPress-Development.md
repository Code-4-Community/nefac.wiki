# Overview
Testing in production is never a good idea, especially with a team of developers who've never used WordPress before. In order to avoid testing new custom blocks on the production WordPress site while still in development, we use [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) to launch a local WordPress instance (in [Docker](https://www.docker.com/)) with the required plugins and styling such that we can test custom blocks and ACF features locally.

### Ongoing work
This tooling feature is tracked in https://github.com/Code-4-Community/nefac/issues/66 and was originally implemented by Troy.

# Usage

## Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- A recent [NodeJS](https://nodejs.org) installation
- [NPM](https://www.npmjs.com/)
- Basic familiarity with Faust.js and related technologies (see https://github.com/Code-4-Community/nefac/wiki/WordPress-Concepts)

Aside from Docker, you should already have most of these prerequisites installed from working on the website.

## Setup
If you haven't already, clone this repository, and `cd` into its root directory.
<br><br>

Install `wp-env` globally. Official documentation about this step can be found [here](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/#installation).
```
npm i -g @wordpress/env
```
<br>

Enter the `wp-env` directory in the repo, and start the WordPress environment. It may take some time to boot up.
> [!TIP]
> If you **just installed Docker**, you will most likely need to **restart your computer** before being able to proceed. Also **make sure that Docker Desktop is running** (even if just in the background). Haven't installed it yet? Scroll back up to Prerequisites!
```
cd wp-env
wp-env start
```
<br>

Eventually, the bootup should complete and you should be greeted with a success message showing what's running on which ports, like this:
```
WordPress development site started at http://localhost:8888
WordPress test site started at http://localhost:8889
MySQL is listening on port 60223
MySQL for automated testing is listening on port 60272

 √ Done! (in 153s 730ms)
```
We aren't using the automated testing features, so you can ignore those. Continue to the next section.

> [!NOTE]
> Remember to [shut down](#cleaning-up) wp-env when you're done!

## Log in to wp-admin
Open the login page of your WordPress instance: http://localhost:8888/wp-admin

The default credentials are:
- Username: `admin`
- Password: `password`

From the admin dashboard, you can change settings, add/edit plugins, add/edit site content, and do anything else you'd like to do. Changes you make within this WordPress instance **will not be tracked in git**.

## Testing Custom Blocks
In this section, we will see how the local WordPress environment we have set up can be used for locally testing custom Faust.js blocks.

`cd` into the `nefac-website` directory of our repo. Follow the usual setup instructions from https://github.com/Code-4-Community/nefac/blob/main/README.md. Afterwards, all your dependencies should be installed.
<br><br>

:warning: **IMPORTANT!** Update your `.env` file in this directory to use the local environment's URL and credentials instead of the corresponding production values. You can copy these from right here (they're not sensitive since they only work locally):
```ini
# Your WordPress site URL
NEXT_PUBLIC_WORDPRESS_URL=http://localhost:8888

# Plugin secret found in WordPress Settings->Faust
FAUST_SECRET_KEY=38a76cc8-4d12-4489-985a-cd25f1b3cfab
```
<br>

Run Faust.js' `blockset` utility. You should see a success message when this operation is finished.
```
npx faust blockset
```
<br>

Return to the wp-admin dashboard in your browser. In the left-hand sidebar, click "Add Page" under the "Pages" menu:
<br><img width="236" height="159" alt="image" src="https://github.com/user-attachments/assets/891197b2-5cbf-441c-b7c4-256c495fb986" />

Now, attempt to insert your custom block on the page using the block editor GUI. You can add new blocks by typing "/" in the text editor field. 
<br><img width="427" height="627" alt="image" src="https://github.com/user-attachments/assets/8d63d5f5-ec78-424b-adbb-9be23e275612" />

After clicking the **Publish** or **Save** button, you should be able to open the live page in a new tab and see the rendered version of the block.
<br><img width="676" height="448" alt="image" src="https://github.com/user-attachments/assets/631133af-e2a8-469d-a07a-8b742b4fd0d9" />

Does it work? It should! If it's not, reach out to the TL for support.

## Cleaning up
To shut down the local WordPress containers, `cd` back to `wp-env` and run:
```
wp-env stop
```
<br>

If you want to delete the containers entirely, perhaps to free up storage or to reset the state of your local environment (which is otherwise persistent), run:
```
wp-env destroy
```
This command will ask for your confirmation; if your goal is to locally delete the containers, you can safely enter 'y'.

There is more official documentation about this process [here](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/#5-reset-the-database) and [here](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/#6-destroy-everything-and-start-again-%f0%9f%94%a5).

# Maintaining
TODO