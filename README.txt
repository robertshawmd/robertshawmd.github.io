Delta Internal Medicine Group – Self-hosted static site
=======================================================

This is a clean, accessible recreation of https://www.shawmedical.ca/
suitable for hosting on any ordinary web server (Apache, Nginx, Netlify,
GitHub Pages, Cloudflare Pages, etc.). No Squarespace or monthly fees required.

Files
-----
index.html          Home page
our-practice.html   About Dr. Shaw
services.html       List of referral services
contact.html        Hours, address, phone & email
styles.css          Shared stylesheet (matched color scheme)
images/             Place your images here

Images expected
---------------
images/robert1.jpg    Main portrait (used on home + practice) – already included
images/robert2.webp   Secondary photo (you supply)
images/robert3.webp   Tertiary photo (you supply)

The original public portrait from the Squarespace site has been downloaded
and saved as images/robert1.jpg. Add robert2.webp and robert3.webp yourself
(or rename/replace). Missing images simply show a broken-image icon; the rest
of the page remains fully usable.

Accessibility (ADA / WCAG 2.1)
------------------------------
- Semantic HTML5 landmarks (header, nav, main, footer)
- Skip-to-content link
- Proper heading hierarchy
- Visible focus outlines
- Sufficient color contrast
- Descriptive alt text on images
- aria-current on active nav items
- Mobile-friendly viewport & responsive layout

How to host
-----------
1. Upload the entire "shawmedical" folder to your web server document root
   (or a subfolder).
2. Point your domain (or a subdomain) at that folder.
3. Done. No build step, no database, no Node.js required.

Optional improvements you can make later
----------------------------------------
- Add a real favicon.ico
- Add Google Analytics or Plausible if desired
- Convert remaining images to WebP yourself for smaller file size
- Add a simple contact form that posts to Formspree / Basin / your own PHP

Phone & address notes
---------------------
Contact page uses the numbers and hours that appear on the original
Squarespace contact page. The structured data on the original site showed a
slightly different phone (604.593.4480) and postal code variant; the visible
contact page values were preferred.
