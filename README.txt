SALUNKE FLOWERS & DECORATORS WEBSITE

1. Open index.html in a browser to preview the website.
2. Business contact details have been added:
   - Phone / WhatsApp: +91 99752 75193
   - Address: Salunke Flowers and Decorators, Ambi Salunke Vasti, Kolhar-Belapur Road, Tal. Rahuri, Dist. Ahilyanagar - 413715
   - No Instagram page is listed.
3. The site uses online image URLs, so an internet connection is needed to load the photos.
4. Free publishing with GitHub Pages:
   - Create or sign in to a GitHub account.
   - Create a public repository named salunke-flowers.
   - Upload index.html (and this README if desired) to the repository root.
   - Open Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
   - GitHub will provide a public website address after deployment.

Note: The photos currently shown are illustrative sample photos, not confirmed photos of your actual products or work. Replace them with your own business photos when available.
gallery

<section id="gallery">
  <h2>Our Decoration Gallery 🌸</h2>
  <p>Beautiful memories created by Salunke Flowers & Decorators</p>

  <div class="gallery-container">
    <div class="photo">
      <img src="images/wedding-garland.jpg" alt="Wedding Garland">
      <h3>Wedding Garlands</h3>
    </div>

    <div class="photo">
      <img src="images/car-decoration.jpg" alt="Car Decoration">
      <h3>Car Decoration</h3>
    </div>

    <div class="photo">
      <img src="images/birthday-decoration.jpg" alt="Birthday Decoration">
      <h3>Birthday Decoration</h3>
    </div>

    <div class="photo">
      <img src="images/baby-welcome.jpg" alt="Baby Welcome">
      <h3>Baby Welcome</h3>
    </div>
  </div>
</section>

<style>
#gallery {
  padding: 40px 20px;
  text-align: center;
}

.gallery-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.photo img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 12px;
}
</style>
