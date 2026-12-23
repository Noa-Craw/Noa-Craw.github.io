# Noa-Craw.github.io

Noa’s personal site, built with Jekyll for GitHub Pages.

## Preview locally

With Ruby 3.3 and Bundler installed, run:

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open `http://localhost:4000`. Restart Jekyll after editing `_config.yml`.

## Make it yours

- Edit the site name, intro, and GitHub link in `_config.yml`.
- Edit the home layout in `index.html`, the bio in `about.md`, and the project list in `projects.md`.
- Add a Markdown file named `_posts/YYYY-MM-DD-your-title.md` with `title` in its YAML front matter. Jekyll will list it on the Notes page.
- Change the palette and type in `assets/css/site.css`. The decorative homepage photo is `assets/images/coastal-fog.jpg`.

<details>
<summary>Homepage image prompt</summary>

The coastal image was made with the built-in image generation tool.

> Use case: photorealistic-natural. Asset for an understated personal website hero. Create a realistic fine-art film photograph of a coastal headland and soft incoming surf, viewed from high on the shore, similar to the landscape of the Pacific Northwest. The dark rocky headland extends from the lower left into the image, foamy water curls around the rocks, fog blends the distant headland and overcast sky. A subdued plum-gray, lilac mist and warmed slate palette, with real photographic texture, soft tonal gradations and gentle grain. Composition is almost square, roughly 5:4 wide, full bleed. Put the horizon around the upper third, with a balanced relationship between the headland and water. Edge-to-edge landscape photograph. No people, structures, typography, frames, text, or marks.

</details>

## Publish on GitHub Pages

Push the site files to `main`. In the GitHub repository, open **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, and save. The site address is `https://noa-craw.github.io/`. See [GitHub’s guide to configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
