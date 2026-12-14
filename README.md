# Amol Bora & Co. website (www.amolbora.com)

Static website for GitHub Pages. No build step is needed: everything in this folder is the finished site.

## Put it live

1. Create a new GitHub repository (for example `amolbora-com`).
2. Upload everything in this folder to the root of the repository, including the hidden `.nojekyll` file and the `CNAME` file.
3. In the repository, go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. Under **Custom domain**, check that it shows `www.amolbora.com` (it is read from the `CNAME` file).
5. At your domain registrar, point the domain to GitHub Pages:
   - `www` → **CNAME** record → `<your-github-username>.github.io`
   - `amolbora.com` (the bare domain) → **A** records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
6. Once GitHub shows the domain as verified, tick **Enforce HTTPS**.

Switching the DNS takes the current WordPress site at amolbora.com offline, so do step 5 only when you are ready.

## Contact form

The form on /contact-us/ opens the visitor's email app with the enquiry written out to ho@amolbora.com. It does not use any outside service.

## Old addresses

Old WordPress page addresses (such as /contact-us-04/ and /building-stability-inspection-ndt/) redirect to the matching new pages, so existing Google links keep working.
