<section id="tours" class="section">
  <h2>Our Tours</h2>
  <div class="tour-grid">

    <!-- Tour Card Example -->
    <div class="tour-card">
      <img src="ashtavinayak.jpg" alt="Ashtavinayak">
      <div class="tour-card-content">
        <h3>Ashtavinayak</h3>
        <p><strong>Duration:</strong> 1 day, 2 nights</p>
        <p><strong>Price:</strong> ₹3,500</p>
        <p><strong>Places Covered:</strong> Morgaon, Siddhatek, Pali, Mahad, Ranjangaon, Lenyadri, Ozar, Chintamani</p>
        <p><strong>Highlights:</strong> Spiritual tour, Temple visits, Local sightseeing</p>
        <a class="btn whatsapp-btn" href="https://wa.me/919822234849?text=Hello%20I%20want%20to%20know%20more%20about%20Ashtavinayak%20tour" target="_blank">Chat on WhatsApp</a>
        <a class="btn" href="tel:8983120920">Inquire</a>
      </div>
    </div>

    <div class="tour-card">
      <img src="southindia.jpg" alt="South India">
      <div class="tour-card-content">
        <h3>South India</h3>
        <p><strong>Duration:</strong> 8 days, 9 nights</p>
        <p><strong>Price:</strong> ₹11,000</p>
        <p><strong>Places Covered:</strong> Chennai, Pondicherry, Mahabalipuram, Bangalore, Mysore, Coorg, Ooty</p>
        <p><strong>Highlights:</strong> Temple visits, Backwaters, Hill stations, Cultural tour</p>
        <a class="btn whatsapp-btn" href="https://wa.me/919822234849?text=Hello%20I%20want%20to%20know%20more%20about%20South%20India%20tour" target="_blank">Chat on WhatsApp</a>
        <a class="btn" href="tel:8983120920">Inquire</a>
      </div>
    </div>

    <div class="tour-card">
      <img src="tirupati.jpg" alt="Tirupati">
      <div class="tour-card-content">
        <h3>Tirupati</h3>
        <p><strong>Duration:</strong> 4 nights, 5 days</p>
        <p><strong>Price:</strong> ₹5,500</p>
        <p><strong>Places Covered:</strong> Tirupati, Tirumala, Chandragiri, Talakona</p>
        <p><strong>Highlights:</strong> Pilgrimage tour, Temple visits, Local sightseeing</p>
        <a class="btn whatsapp-btn" href="https://wa.me/919822234849?text=Hello%20I%20want%20to%20know%20more%20about%20Tirupati%20tour" target="_blank">Chat on WhatsApp</a>
        <a class="btn" href="tel:8983120920">Inquire</a>
      </div>
    </div>

    <div class="tour-card">
      <img src="rajasthan.jpg" alt="Rajasthan">
      <div class="tour-card-content">
        <h3>Rajasthan</h3>
        <p><strong>Duration:</strong> 6 days, 7 nights</p>
        <p><strong>Price:</strong> ₹9,000</p>
        <p><strong>Places Covered:</strong> Jaipur, Jodhpur, Udaipur, Jaisalmer, Pushkar</p>
        <p><strong>Highlights:</strong> Forts, Palaces, Desert Safari, Cultural tour</p>
        <a class="btn whatsapp-btn" href="https://wa.me/919822234849?text=Hello%20I%20want%20to%20know%20more%20about%20Rajasthan%20tour" target="_blank">Chat on WhatsApp</a>
        <a class="btn" href="tel:8983120920">Inquire</a>
      </div>
    </div>

    <div class="tour-card">
      <img src="goa.jpg" alt="Goa">
      <div class="tour-card-content">
        <h3>Goa</h3>
        <p><strong>Duration:</strong> 3 days, 4 nights</p>
        <p><strong>Price:</strong> ₹6,500</p>
        <p><strong>Places Covered:</strong> Panaji, Baga Beach, Anjuna Beach, Old Goa Churches</p>
        <p><strong>Highlights:</strong> Beaches, Nightlife, Water sports, Heritage sites</p>
        <a class="btn whatsapp-btn" href="https://wa.me/919822234849?text=Hello%20I%20want%20to%20know%20more%20about%20Goa%20tour" target="_blank">Chat on WhatsApp</a>
        <a class="btn" href="tel:8983120920">Inquire</a>
      </div>
    </div>

    <div class="tour-card">
      <img src="himachal.jpg" alt="Himachal Pradesh">
      <div class="tour-card-content">
        <h3>Himachal Pradesh</h3>
        <p><strong>Duration:</strong> 7 days, 8 nights</p>
        <p><strong>Price:</strong> ₹12,500</p>
        <p><strong>Places Covered:</strong> Shimla, Manali, Solang Valley, Rohtang Pass, Dharamshala</p>
        <p><strong>Highlights:</strong> Mountains, Adventure, Nature, Scenic views</p>
        <a class="btn whatsapp-btn" href="https://wa.me/919822234849?text=Hello%20I%20want%20to%20know%20more%20about%20Himachal%20Pradesh%20tour" target="_blank">Chat on WhatsApp</a>
        <a class="btn" href="tel:8983120920">Inquire</a>
      </div>
    </div>

  </div>
</section>

<style>
.tour-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  padding: 20px 0;
}

.tour-card {
  border: 1px solid #ccc;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  transition: transform 0.3s;
  display: flex;
  flex-direction: column;
}

.tour-card:hover {
  transform: translateY(-5px);
}

.tour-card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

.tour-card-content {
  padding: 15px;
  flex: 1;
}

.tour-card-content h3 {
  margin: 0 0 10px;
  font-size: 18px;
}

.tour-card-content p {
  margin: 5px 0;
  font-size: 14px;
}

.btn {
  display: inline-block;
  margin-top: 10px;
  padding: 8px 12px;
  background: #0077cc;
  color: #fff;
  text-decoration: none;
  border-radius: 5px;
  font-size: 14px;
}

.btn:hover {
  background: #005fa3;
}

.whatsapp-btn {
  background: #25D366;
  margin-right: 5px;
}

.whatsapp-btn:hover {
  background: #1ebe57;
}
</style>
<!-- Chatbot Widget -->
<div id="chatbot">
  <div id="chat-header">Travel Assistant</div>
  <div id="chat-body"></div>
  <input type="text" id="chat-input" placeholder="Ask about tours or trips..." />
  <button id="send-btn">Send</button>
</div>

<style>
#chatbot {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 300px;
  border: 2px solid #0077cc;
  border-radius: 10px;
  font-family: Arial, sans-serif;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  background: #fff;
  z-index: 9999;
}
#chat-header {
  background: #0077cc;
  color: #fff;
  padding: 10px;
  text-align: center;
  font-weight: bold;
  border-top-left-radius: 8px;
  border-top-right-radius: 8px;
}
#chat-body {
  height: 250px;
  overflow-y: auto;
  padding: 10px;
  border-bottom: 1px solid #ccc;
}
#chat-input {
  width: calc(100% - 60px);
  padding: 5px;
  border: none;
  border-top: 1px solid #ccc;
  outline: none;
}
#send-btn {
  width: 50px;
  border: none;
  background: #0077cc;
  color: white;
  cursor: pointer;
  outline: none;
}
.bot-msg, .user-msg {
  margin: 5px 0;
  padding: 8px;
  border-radius: 5px;
  font-size: 14px;
}
.bot-msg {
  background: #f1f1f1;
  text-align: left;
}
.user-msg {
  background: #0077cc;
  color: #fff;
  text-align: right;
}
</style>

<script>
// Trip data
const tripsInfo = [
  {name: "Ashtavinayak", duration: "1 day, 2 nights", price: "₹3,500", places: "Morgaon, Siddhatek, Pali, Mahad, Ranjangaon, Lenyadri, Ozar, Chintamani"},
  {name: "South India", duration: "8 days, 9 nights", price: "₹11,000", places: "Chennai, Pondicherry, Mahabalipuram, Bangalore, Mysore, Coorg, Ooty"},
  {name: "Tirupati", duration: "4 nights, 5 days", price: "₹5,500", places: "Tirupati, Tirumala, Chandragiri, Talakona"},
  {name: "Rajasthan", duration: "6 days, 7 nights", price: "₹9,000", places: "Jaipur, Jodhpur, Udaipur, Jaisalmer, Pushkar"},
  {name: "Goa", duration: "3 days, 4 nights", price: "₹6,500", places: "Panaji, Baga Beach, Anjuna Beach, Old Goa Churches"},
  {name: "Himachal Pradesh", duration: "7 days, 8 nights", price: "₹12,500", places: "Shimla, Manali, Solang Valley, Rohtang Pass, Dharamshala"}
];

const chatBody = document.getElementById('chat-body');
const chatInput = document.getElementById('chat-input');
const sendBtn = document.getElementById('send-btn');

// Function to add messages
function addMessage(msg, sender){
  const div = document.createElement('div');
  div.textContent = msg;
  div.className = sender === 'bot' ? 'bot-msg' : 'user-msg';
  chatBody.appendChild(div);
  chatBody.scrollTop = chatBody.scrollHeight;
}

// Initial greeting
window.onload = function(){
  addMessage("Hello! I am your travel assistant. You can ask me about tours, trip details, or how to inquire.", 'bot');
}

// Bot reply logic
function botReply(message){
  message = message.toLowerCase();

  if(message.includes("hi") || message.includes("hello")){
    return "Hello! I am your travel assistant. I can provide info about all trips we offer.";
  }

  if(message.includes("tours") || message.includes("trips") || message.includes("packages") || message.includes("information")){
    // Show all trips info
    let allTrips = tripsInfo.map(t => `${t.name}: Duration - ${t.duration}, Price - ${t.price}, Places Covered - ${t.places}`).join("\n\n");
    return allTrips + "\n\nFor detailed info on any trip, please chat with us on WhatsApp at +91 8983120920 or +91 9822234849.";
  }

  // If user asks about specific trip
  for(let t of tripsInfo){
    if(message.includes(t.name.toLowerCase())){
      return "Sir/Madam, we have many trips. Please chat with us on WhatsApp at +91 8983120920 or +91 9822234849 for detailed info.";
    }
  }

  if(message.includes("whatsapp") || message.includes("chat")){
    return "You can chat with us on WhatsApp: https://wa.me/9198234849 or https://wa.me/91898312092";
  }

  if(message.includes("call") || message.includes("inquire") || message.includes("phone")){
    return "You can call us at 8983120920 for inquiries.";
  }

  return "Sorry, I didn't understand that. You can ask me about tours, trips, or how to inquire via WhatsApp or phone.";
}

// Send button
sendBtn.addEventListener('click', ()=>{
  const userMsg = chatInput.value.trim();
  if(userMsg === "") return;
  addMessage(userMsg, 'user');
  const reply = botReply(userMsg);
  addMessage(reply, 'bot');
  chatInput.value = "";
});

// Enter key
chatInput.addEventListener('keypress', function(e){
  if(e.key === 'Enter'){ sendBtn.click(); }
});
</script>
<!-- Space AI Widget -->
<div id="space-ai">
  <div id="space-header">Space AI</div>
  <div id="space-body"></div>
  <div id="space-input-container">
    <input type="text" id="space-input" placeholder="Ask me anything about trips..." />
    <button id="space-send">Search</button>
  </div>
</div>

<style>
#space-ai {
  position: fixed;
  bottom: 20px;
  left: 20px;
  width: 350px;
  border: 2px solid #333;
  border-radius: 12px;
  font-family: Arial, sans-serif;
  background: #1c1c1c;
  color: #fff;
  z-index: 9999;
  display: flex;
  flex-direction: column;
}
#space-header {
  background: #444;
  padding: 10px;
  text-align: center;
  font-weight: bold;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
}
#space-body {
  flex: 1;
  padding: 10px;
  overflow-y: auto;
}
#space-input-container {
  display: flex;
  border-top: 1px solid #555;
}
#space-input {
  flex: 1;
  padding: 8px;
  border: none;
  outline: none;
  font-size: 14px;
  background: #333;
  color: #fff;
}
#space-send {
  width: 70px;
  border: none;
  background: #0077cc;
  color: white;
  cursor: pointer;
  font-weight: bold;
}
.message {
  margin: 5px 0;
  padding: 8px;
  border-radius: 5px;
  font-size: 14px;
}
.user-msg {
  background: #0077cc;
  text-align: right;
}
.ai-msg {
  background: #555;
  text-align: left;
}
</style>

<script>
// Trip info for Space AI
const trips = [
  {name: "Ashtavinayak", duration: "1 day, 2 nights", price: "₹3,500", places: "Morgaon, Siddhatek, Pali, Mahad, Ranjangaon, Lenyadri, Ozar, Chintamani"},
  {name: "South India", duration: "8 days, 9 nights", price: "₹11,000", places: "Chennai, Pondicherry, Mahabalipuram, Bangalore, Mysore, Coorg, Ooty"},
  {name: "Tirupati", duration: "4 nights, 5 days", price: "₹5,500", places: "Tirupati, Tirumala, Chandragiri, Talakona"},
  {name: "Rajasthan", duration: "6 days, 7 nights", price: "₹9,000", places: "Jaipur, Jodhpur, Udaipur, Jaisalmer, Pushkar"},
  {name: "Goa", duration: "3 days, 4 nights", price: "₹6,500", places: "Panaji, Baga Beach, Anjuna Beach, Old Goa Churches"},
  {name: "Himachal Pradesh", duration: "7 days, 8 nights", price: "₹12,500", places: "Shimla, Manali, Solang Valley, Rohtang Pass, Dharamshala"}
];

const spaceBody = document.getElementById('space-body');
const spaceInput = document.getElementById('space-input');
const spaceSend = document.getElementById('space-send');

function addSpaceMessage(msg, sender){
  const div = document.createElement('div');
  div.textContent = msg;
  div.className = 'message ' + (sender === 'user' ? 'user-msg' : 'ai-msg');
  spaceBody.appendChild(div);
  spaceBody.scrollTop = spaceBody.scrollHeight;
}

// Initial greeting
window.onload = function(){
  addSpaceMessage("Hello! I am Space AI. You can ask me about all trips and packages we offer.", 'ai');
}

// Space AI reply logic
function spaceReply(message){
  message = message.toLowerCase();

  if(message.includes("hi") || message.includes("hello")){
    return "Hello! Ask me about tours, duration, price, or places covered.";
  }

  if(message.includes("trips") || message.includes("tours") || message.includes("packages")){
    let info = trips.map(t => `${t.name}: Duration - ${t.duration}, Price - ${t.price}, Places Covered - ${t.places}`).join("\n\n");
    return info + "\n\nFor detailed info on any specific trip, please WhatsApp us at +91 8983120920 or +91 9822234849.";
  }

  for(let t of trips){
    if(message.includes(t.name.toLowerCase())){
      return "We have many trips. Please chat with us on WhatsApp at +91 8983120920 or +91 9822234849 for detailed info.";
    }
  }

  if(message.includes("whatsapp") || message.includes("chat")){
    return "Chat with us on WhatsApp: https://wa.me/91898312092 or https://wa.me/919822234849";
  }

  if(message.includes("call") || message.includes("phone") || message.includes("inquire")){
    return "You can call us at 8983120920 for inquiries.";
  }

  return "Sorry, I didn't understand. You can ask about tours, duration, price, places, or inquire via WhatsApp or call.";
}

// Send message
spaceSend.addEventListener('click', ()=>{
  const userMsg = spaceInput.value.trim();
  if(userMsg === "") return;
  addSpaceMessage(userMsg, 'user');
  const reply = spaceReply(userMsg);
  addSpaceMessage(reply, 'ai');
  spaceInput.value = "";
});

// Enter key
spaceInput.addEventListener('keypress', function(e){
  if(e.key === 'Enter'){ spaceSend.click(); }
});
</script>
<!-- Payment Section -->
<section id="payment" class="section">
  <h2>Make a Payment</h2>
  <p>Pay securely via UPI. Use UPI ID: <strong>9822234849@ybl</strong></p>
  
  <!-- Payment Button -->
  <a href="upi://pay?pa=9822234849@ybl&pn=YourTravelCompany&tn=TourPayment&am=0&cu=INR" class="btn" id="upi-pay-btn">Pay via UPI</a>

  <p>Or, copy UPI ID and pay manually: <strong>9822234849@ybl</strong></p>
</section>

<style>
#payment {
  padding: 20px;
  max-width: 400px;
  margin: 40px auto;
  border: 2px solid #0077cc;
  border-radius: 10px;
  text-align: center;
  font-family: Arial, sans-serif;
}
#payment h2 {
  margin-bottom: 10px;
}
#payment p {
  margin: 10px 0;
  font-size: 16px;
}
.btn {
  display: inline-block;
  padding: 10px 20px;
  background: #0077cc;
  color: #fff;
  border-radius: 5px;
  text-decoration: none;
  margin-top: 10px;
  font-weight: bold;
}
.btn:hover {
  background: #005fa3;
}
</style>
upi://pay?pa=9822234849@ybl&pn=YourTravelCompany&tn=TourPayment&am=0&cu=INR
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Comments & Reviews</title>
  <link rel="stylesheet" href="comments.css">
</head>
<body>
  <div class="review-section">
    <h2>Customer Reviews</h2>

    <form id="reviewForm">
      <input type="text" id="name" placeholder="Your Name" required>
      <textarea id="comment" placeholder="Write your review..." required></textarea>
      <select id="rating" required>
        <option value="">Rate us</option>
        <option value="5">5 - Excellent</option>
        <option value="4">4 - Very Good</option>
        <option value="3">3 - Good</option>
        <option value="2">2 - Fair</option>
        <option value="1">1 - Poor</option>
      </select>
      <button type="submit">Submit Review</button>
    </form>

    <div id="reviewsList">
      <!-- Reviews will appear here -->
    </div>
  </div>

  <script src="comments.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  background: #f8f8f8;
  padding: 20px;
}

.review-section {
  max-width: 600px;
  margin: auto;
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

h2 {
  text-align: center;
  color: #333;
}

form input, form textarea, form select {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  border-radius: 5px;
  border: 1px solid #ccc;
  box-sizing: border-box;
}

form button {
  padding: 10px 20px;
  background: #28a745;
  color: #fff;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

form button:hover {
  background: #218838;
}

.review-item {
  background: #f1f1f1;
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
}

.review-item h4 {
  margin: 0;
  color: #333;
}

.review-item p {
  margin: 5px 0;
}

.review-item .rating {
  color: #ffb400;
}
// Fetch saved reviews from localStorage or initialize empty array
let reviews = JSON.parse(localStorage.getItem('reviews')) || [];

// Function to display reviews
function displayReviews() {
  const reviewsList = document.getElementById('reviewsList');
  reviewsList.innerHTML = '';
  reviews.forEach(review => {
    const reviewDiv = document.createElement('div');
    reviewDiv.classList.add('review-item');
    reviewDiv.innerHTML = `
      <h4>${review.name}</h4>
      <p class="rating">Rating: ${'★'.repeat(review.rating)}${'☆'.repeat(5 - review.rating)}</p>
      <p>${review.comment}</p>
    `;
    reviewsList.appendChild(reviewDiv);
  });
}

// Add event listener to form
document.getElementById('reviewForm').addEventListener('submit', function(e) {
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const comment = document.getElementById('comment').value.trim();
  const rating = parseInt(document.getElementById('rating').value);

  if(name && comment && rating) {
    reviews.push({ name, comment, rating });
    localStorage.setItem('reviews', JSON.stringify(reviews));
    displayReviews();
    this.reset();
  }
});

// Display reviews on page load
displayReviews();
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Upload Photos & Videos</title>
  <link rel="stylesheet" href="media.css">
</head>
<body>
  <div class="media-section">
    <h2>Upload Your Photos & Videos</h2>

    <form id="mediaForm">
      <input type="file" id="mediaInput" accept="image/*,video/*" multiple>
      <button type="submit">Upload</button>
    </form>

    <div id="mediaPreview">
      <!-- Uploaded media will appear here -->
    </div>
  </div>

  <script src="media.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  background: #f8f8f8;
  padding: 20px;
}

.media-section {
  max-width: 700px;
  margin: auto;
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

h2 {
  text-align: center;
  color: #333;
}

form input {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  border-radius: 5px;
  border: 1px solid #ccc;
}

form button {
  padding: 10px 20px;
  background: #007bff;
  color: #fff;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

form button:hover {
  background: #0056b3;
}

#mediaPreview {
  margin-top: 20px;
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
}

.media-item {
  width: 200px;
  border-radius: 10px;
  overflow: hidden;
  background: #f1f1f1;
  text-align: center;
}

.media-item img, .media-item video {
  width: 100%;
  display: block;
}
const mediaForm = document.getElementById('mediaForm');
const mediaInput = document.getElementById('mediaInput');
const mediaPreview = document.getElementById('mediaPreview');

mediaForm.addEventListener('submit', function(e) {
  e.preventDefault();
  const files = mediaInput.files;

  if(files.length === 0) {
    alert('Please select photos or videos to upload.');
    return;
  }

  for(let i = 0; i < files.length; i++) {
    const file = files[i];
    const reader = new FileReader();

    reader.onload = function(event) {
      const mediaDiv = document.createElement('div');
      mediaDiv.classList.add('media-item');

      if(file.type.startsWith('image/')) {
        mediaDiv.innerHTML = `<img src="${event.target.result}" alt="Uploaded Image">`;
      } else if(file.type.startsWith('video/')) {
        mediaDiv.innerHTML = `<video controls src="${event.target.result}"></video>`;
      }

      mediaPreview.appendChild(mediaDiv);
    }

    reader.readAsDataURL(file);
  }

  mediaForm.reset();
});
