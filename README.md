# towbrother.com

Static site deployed on Vercel.

If you add or change Tailwind classes in any HTML file, rebuild the stylesheet:

    npx tailwindcss@3 -i assets/tailwind.input.css -o assets/site.css --minify

then change the `?v=` value on the `site.css` link in the HTML files so browsers fetch the new copy.

New pages: add the file, link to it, and add its URL to `sitemap.xml`. URLs have no `.html`.
