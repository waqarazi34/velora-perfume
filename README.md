# Velora Eau de Parfum

Entrepreneurship project website for Velora (Femme and Homme, 50 ml Eau de Parfum).

Single-file site: all photos are embedded in `index.html`, so there is nothing else to upload.

## Add your social media links
Open `index.html` and search for `var L={`. Paste each full link (starting with https://) between the quotes:

    var L={whatsapp:"...",instagram:"https://...",facebook:"",tiktok:"",youtube:"",linkedin:"",x:"",snapchat:"",pinterest:"",daraz:""};

Empty slots show on the website as "Coming soon". Filled slots become clickable "Follow" buttons.

## Change prices
Search for `Rs. 2,100` and `Rs. 3,600` (also in the `var P=` line near the end of the file).
