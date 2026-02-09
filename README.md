# Taniti Tourism Website - Interactive Prototype

This is an interactive HTML prototype for the Taniti tourism website, designed to address the current website's issues and incorporate usability feedback.

## Features

- Clear, reduced navigation menu
- Mobile-responsive design
- Organized content across multiple pages
- Quick links on homepage for attractions and lodging
- Transportation information split into "To the Island" and "Around the Island"
- Booking inquiry form
- Interactive elements with hover states and mobile menu

## Running the Prototype

### Option 1: Python HTTP Server

1. Open a terminal in this directory
2. Run: `python3 -m http.server 8000`
3. Open your browser and navigate to: `http://localhost:8000`

### Option 2: Node.js HTTP Server

1. Install http-server globally: `npm install -g http-server`
2. Run: `http-server -p 8000`
3. Open your browser and navigate to: `http://localhost:8000`

### Option 3: Direct File Access

Simply open `index.html` in your web browser. Note that some features may work better with a local server.

## Project Structure

- `index.html` - Homepage with hero section and quick links
- `attractions.html` - Attractions and activities page
- `lodging.html` - Accommodation options
- `dining.html` - Restaurant and grocery information
- `transportation.html` - Transportation to and around the island
- `booking.html` - Booking inquiry form and contact information
- `styles.css` - Main stylesheet with responsive design
- `script.js` - JavaScript for interactivity (mobile menu, form handling)

## Design Decisions

### Navigation
- Reduced to 6 main items (Home, Attractions, Lodging, Dining, Transportation, Book Now) based on usability feedback
- Mobile hamburger menu for smaller screens

### Transportation
- Split into two clear sections: "Getting to Taniti" and "Getting Around Taniti" as per user feedback
- Each section clearly separated for easier scanning

### Homepage
- Quick links section added for attractions and lodging (per user feedback)
- Essential information highlights for quick reference

## Image Attributions

All images used in this prototype are from Unsplash and are free to use. Below are the image sources:

### Homepage (index.html)
- Hero image (tropical beach): https://unsplash.com/photos/tropical-beach-with-palm-trees
  - Photo by Unsplash user, accessed via Unsplash API
  - URL: https://images.unsplash.com/photo-1507525428034-b723cf961d3e
- Quick link - Attractions (tropical beach): https://images.unsplash.com/photo-1512343879784-a960bf40e7f2
- Quick link - Lodging (resort hotel): https://images.unsplash.com/photo-1566073771259-6a8506099945

### Attractions Page (attractions.html)
- Beaches: https://images.unsplash.com/photo-1507525428034-b723cf961d3e
- Rainforest: https://images.unsplash.com/photo-1441974231531-c6227db76b6e
- Active Volcano: https://images.unsplash.com/photo-1506905925346-21bda4d32df4
- Snorkeling: https://images.unsplash.com/photo-1530549387789-4c1017266635
- Fishing Tours: https://images.unsplash.com/photo-1559827260-dc66d52bef19
- Zip-lining: https://images.unsplash.com/photo-1559827260-dc66d52bef19
- Helicopter Rides: https://images.unsplash.com/photo-1512343879784-a960bf40e7f2
- Golf Course: https://images.unsplash.com/photo-1530549387789-4c1017266635
- History Museum: https://images.unsplash.com/photo-1441974231531-c6227db76b6e

### Lodging Page (lodging.html)
- Four-Star Resort: https://images.unsplash.com/photo-1566073771259-6a8506099945
- Family-Owned Hotels: https://images.unsplash.com/photo-1551882547-ff40c63fe5fa
- Bed & Breakfasts: https://images.unsplash.com/photo-1555854877-bab0e564b8d5
- Hostel: https://images.unsplash.com/photo-1542718610-a1d656d1884c
- Beach Houses: https://images.unsplash.com/photo-1522708323590-d24dbb6b0267
- Private Condos: https://images.unsplash.com/photo-1502672260266-1c1ef2d93688

### Dining Page (dining.html)
- Local Cuisine: https://images.unsplash.com/photo-1555939594-58d7cb561ad1
- American-Style: https://images.unsplash.com/photo-1550966871-3ed3cdb5ed0c
- Pan-Asian Cuisine: https://images.unsplash.com/photo-1551218808-94e220e084d2

### Transportation Page (transportation.html)
- Airplane: https://images.unsplash.com/photo-1436491865332-7a61a109cc05
- Cruise Ship: https://images.unsplash.com/photo-1559827260-dc66d52bef19
- Public Bus: https://images.unsplash.com/photo-1544620347-c4fd4a3d5957
- Taxi: https://images.unsplash.com/photo-1449824913935-59a10b8d2000
- Rental Car: https://images.unsplash.com/photo-1492144534655-ae79c964c9d7
- Bicycle: https://images.unsplash.com/photo-1558618666-fcd25c85cd64

All images are licensed under the Unsplash License, which allows free use for commercial and non-commercial purposes. Attribution is appreciated but not required.

## Browser Compatibility

This prototype has been tested and works on:
- Chrome/Edge (latest versions)
- Firefox (latest versions)
- Safari (latest versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- This is a prototype for demonstration purposes
- The booking form does not actually submit data to a server
- All links are functional and navigate between pages
- The design focuses on usability and information architecture rather than visual polish
