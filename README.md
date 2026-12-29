# Pepper Table

A responsive, static restaurant website concept built around an illustrative Nigerian menu. This is a portfolio project, not a real restaurant. It has no orders, bookings, location, prices, opening hours, or allergen guarantees.

## Pages and interactions

- `index.html`: home, featured dishes, and links into the menu.
- `menu.html`: seven sample dishes, live text search, category filters, result count, and empty state.
- `story.html`: the idea behind the concept.
- `styles.css` and `script.js`: responsive design and menu/navigation behavior. No dependencies or build step.
- `assets/`: optimized WebP food imagery and SVG favicon. The food photographs are real, free-licence Pexels photographs of jollof with grilled chicken, egusi soup and grilled tilapia, credited at the end of this file. They are stock photographs, so they do not depict a real kitchen or product.

## Run and deploy

Open `index.html` in a browser or serve this folder with `python -m http.server 8000`. For Vercel, import the GitHub repository as an **Other** framework, leave the build command empty, and deploy the repository root as the output directory. The `.html` pages have direct URLs, such as `/menu.html`.

In Termux after downloading the zip into Downloads:

```sh
cd ~/projects
unzip -o ~/storage/downloads/pepper-table-site.zip
cd pepper-table-site
git init -b main
git add .
git commit -m "Build Pepper Table restaurant concept"
gh repo create SwiftDG/pepper-table-site --public --source=. --remote=origin --push
```

The `gh repo create` command requires GitHub CLI authentication. If this repository name is taken, choose another name. Then import that GitHub repository into Vercel. Each later edit can be deployed with `git add . && git commit -m "Describe change" && git push`.

## Turning this into a real restaurant site

Replace the fictional name, sample menu and stock photos with approved business content; verify every price, ingredient and allergen statement. Add real contact, address, hours, ordering and reservation links only after the service exists and works. On the final domain, add canonical URLs, an accurate sitemap and `robots.txt`, relevant social preview images, and truthful Restaurant structured data. Submit the sitemap in Google Search Console and test real pages on mobile and with a keyboard. Search visibility depends on crawlability and relevance; indexing and ranking are not guaranteed.

## Photos

The dish photos are real, free-licence photographs from Pexels, used under the Pexels licence (free for commercial use, no attribution required). They are credited here anyway, and cropped and re-encoded as WebP at the sizes the layout uses.

- Hero, jollof with grilled fish and skewers: https://www.pexels.com/photo/rice-with-fish-and-vegetables-on-a-serving-dish-13915043/
- Jollof and grilled chicken: https://www.pexels.com/photo/grilled-chicken-with-jollof-rice-and-vegetables-40262791/
- Egusi soup: https://www.pexels.com/photo/spicy-nigerian-egusi-soup-in-red-bowl-35490114/
- Grilled tilapia: https://www.pexels.com/photo/grilled-whole-fish-with-herbs-on-white-plate-36378587/

Nothing on this site is an AI-generated image.
