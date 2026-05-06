
#  FreeAPI – YouTube Videos Listing UI

A modern frontend application that fetches and displays YouTube videos using a free API. This project demonstrates how to build a responsive video listing interface with search, thumbnails, and dynamic data rendering.

---

##  Features

*  Fetch and display YouTube videos
*  Search functionality
*  Video thumbnails with titles & descriptions
*  Fully responsive UI
*  Fast and lightweight
*  Dynamic API data rendering
*  Pagination / Load More (optional)

---

##  Tech Stack

* Frontend: HTML, CSS, JavaScript (or React.js)
* API: YouTube Data API / FreeAPI
* HTTP Client: Fetch API / Axios
* Styling: CSS / Tailwind / Bootstrap (optional)

---

##  Project Structure

```id="8hb2dr"
youtube-videos-ui/
│
├── src/
│   ├── components/
│   │   └── VideoCard.js
│   │
│   ├── pages/
│   │   └── Home.js
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── styles/
│   │   └── styles.css
│   │
│   └── App.js
│
├── public/
│   └── index.html
│
├── .env
├── package.json
└── README.md
```

---

##  Installation & Setup

1. Clone the repository:

```bash id="6cde93"
git clone https://github.com/your-username/youtube-videos-ui.git
cd youtube-videos-ui
```

2. Install dependencies:

```bash id="0oy2zb"
npm install
```

3. Add environment variables:

```id="prrj9g"
REACT_APP_API_KEY=your_api_key_here
REACT_APP_BASE_URL=https://api.example.com
```

4. Start the development server:

```bash id="76zjw3"
npm start
```

---

##  API Usage

### 🔹 Fetch Videos

```id="ubd6d2"
GET /videos
```

**Example Request:**

```id="23m0qh"
https://api.example.com/videos?q=music
```

**Response Format:**

```json id="1z7c82"
{
  "videos": [
    {
      "id": "abc123",
      "title": "Sample Video",
      "thumbnail": "https://img.youtube.com/...",
      "channel": "Channel Name"
    }
  ]
}
```

---

##  Components Overview

* **VideoCard** – Displays video thumbnail, title, and channel
* **SearchBar** – Handles user input and search queries
* **VideoList** – Renders list of fetched videos
* **Loader** – Shows loading state while fetching data

---

##  UI Features

* Clean card-based layout
* Hover effects on video cards
* Responsive grid system
* Mobile-friendly design

---

##  Testing

You can test API calls using:

* Postman
* Browser DevTools (Network tab)

---

##  Future Improvements

*  Video player integration
*  Like / Save videos feature
*  Category-based filtering
*  Dark mode
*  User authentication
*  Infinite scrolling

---

##  Contributing

Contributions are welcome!
Fork the repo and submit a pull request.


