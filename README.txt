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

  <div class="gallery-container">

    <img src="images/decoration1.jpeg" alt="Flower Decoration">
    <img src="images/decoration2.jpeg" alt="Wedding Decoration">
    <img src="images/decoration3.jpeg" alt="Event Decoration">
    <img src="images/decoration4.jpeg" alt="Stage Decoration">
    <img src="images/decoration5.jpeg" alt="Floral Decoration">

  </div>
</section>

<style>
.gallery-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  padding: 20px;
}

.gallery-container img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  border-radius: 15px;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.gallery-container img:hover {
  transform: scale(1.04);
}
</style>
