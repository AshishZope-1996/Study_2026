# Project: Premium Interactive Birthday Invitation Website

Act as a world-class UI/UX designer, creative frontend developer, and motion designer.

Create an exceptionally beautiful, premium, modern, and fully responsive **Interactive Birthday Invitation Website**.

The website should feel like an exclusive digital birthday invitation experience, combining elegant design, delightful animations, interactive gift boxes, and a memorable invitation-opening experience.

Do not create a generic birthday landing page. Build an immersive, multi-section experience that makes guests excited to attend the celebration.

## 1. TECHNICAL REQUIREMENTS

- HTML5, CSS3, and JavaScript (or React if supported).
- Fully responsive across mobile, tablet, and desktop.
- Smooth animations and transitions.
- Clean, modular, maintainable code.
- Use CSS variables for theme customization.
- Store all event information in a separate `config.json` file.
- Never hardcode event details inside HTML or JavaScript.
- All content must be dynamically populated from configuration.
- Use optimized assets and lazy loading where appropriate.

## 2. CONFIGURATION JSON

Create a centralized `config.json` containing all editable information.

Example:

{
  "event": {
    "title": "You're Invited!",
    "subtitle": "Let's Celebrate Together",
    "eventType": "Birthday Celebration",
    "celebrantName": "YOUR NAME",
    "age": 25,
    "date": "2027-01-25",
    "startTime": "18:00",
    "endTime": "22:00",
    "timezone": "Asia/Kolkata",
    "dateDisplay": "25 January 2027",
    "theme": "Royal Celebration",
    "dressCode": "Smart Casual"
  },

  "venue": {
    "name": "The Grand Celebration Hall",
    "address": "Complete Venue Address",
    "city": "Pune",
    "state": "Maharashtra",
    "country": "India",
    "googleMapsUrl": "https://maps.google.com/?q=VENUE",
    "latitude": "",
    "longitude": "",
    "parkingAvailable": true
  },

  "host": {
    "name": "Your Name",
    "contact": "+91XXXXXXXXXX"
  },

  "invitation": {
    "headline": "A Special Day Deserves Special People",
    "message": "Your presence would make my birthday even more memorable. Come celebrate, laugh, dance, and create beautiful memories with us!",
    "footerMessage": "Can't wait to celebrate with you!",
    "showCountdown": true,
    "showRsvp": true,
    "showGiftSection": true
  },

  "rsvp": {
    "enabled": true,
    "deadline": "2027-01-20",
    "confirmationMessage": "Your presence means everything. See you there!"
  },

  "social": {
    "instagram": "",
    "hashtag": "#BirthdayCelebration"
  },

  "design": {
    "primaryColor": "#D4AF37",
    "secondaryColor": "#171329",
    "backgroundColor": "#0D0B18",
    "accentColor": "#F5D98B",
    "fontHeading": "Playfair Display",
    "fontBody": "Poppins",
    "musicEnabled": true,
    "defaultMusic": "",
    "animationsEnabled": true
  }
}

IMPORTANT:
- The configuration file must be the single source of truth.
- Changing the date, venue, celebrant name, timing, colors, or message should automatically update the complete website.
- Display the date and time in a human-readable format.
- Use the configured timezone for countdown calculations.
- Do not expose private contact information unnecessarily.

## 3. DESIGN DIRECTION

Create a luxurious birthday invitation aesthetic.

Visual inspiration:
- Luxury wedding invitation websites.
- Premium animated digital greeting cards.
- Royal gold and midnight black themes.
- Cinematic invitation experiences.
- Elegant typography and subtle particle animations.

Color palette:
- Midnight black: #0D0B18
- Royal purple: #25183F
- Champagne gold: #D4AF37
- Soft cream: #FFF7E8
- White: #FFFFFF

Use:
- Elegant serif typography for headings.
- Modern sans-serif typography for body content.
- Gold gradients and subtle glowing elements.
- Glassmorphism for selected information cards.
- Beautiful decorative borders.
- Soft shadows and cinematic lighting.

Avoid excessive colors, clutter, and childish design.

## 4. SECTION 1 — OPEN THE INVITATION

This is the most important feature.

When a visitor opens the website, show a beautiful sealed digital invitation envelope.

Design:
- Full-screen midnight background.
- Glowing golden particles.
- A luxurious envelope in the center.
- Golden wax seal with an elegant birthday emblem.
- Text: "You've Received a Special Invitation"
- Subtext: "A little surprise is waiting for you..."

Add a premium button:

"OPEN YOUR INVITATION"

On clicking:
1. Play a subtle opening sound.
2. Animate the wax seal breaking.
3. Animate the envelope opening.
4. Reveal the invitation card with a smooth 3D animation.
5. Trigger golden confetti.
6. Gradually reveal the birthday celebrant's name.
7. Display a beautiful welcome message.

Add a Skip Animation option for visitors.

The animation must be smooth and optimized for mobile.

## 5. SECTION 2 — BIRTHDAY HERO

Create a beautiful hero section.

Content:

"YOU ARE CORDIALLY INVITED"

"Let's Celebrate!"

[CELEBRANT NAME]

"Another year, another beautiful reason to celebrate life!"

Include:
- Birthday age (if configured).
- Animated birthday candles.
- Floating golden particles.
- Beautiful background gradients.
- A premium birthday illustration or photo.
- Animated call-to-action button.

Button: "EXPLORE INVITATION"

## 6. SECTION 3 — COUNTDOWN TIMER

Display a live countdown to the birthday celebration.

Show:

- Days
- Hours
- Minutes
- Seconds

Design the countdown using individual glass-style cards with golden outlines.

When the countdown reaches zero, show:

"THE CELEBRATION HAS BEGUN!"

Countdown must automatically use the date and time from config.json.

## 7. SECTION 4 — EVENT DETAILS

Create an elegant event details section.

Display:

- Birthday celebrant's name.
- Event date.
- Day of the week.
- Start time and end time.
- Venue name.
- Complete venue address.
- Dress code.
- Parking information.

Use beautiful icons and individual cards.

Add buttons:

"ADD TO GOOGLE CALENDAR"

"GET DIRECTIONS"

"VIEW ON GOOGLE MAPS"

Generate the Google Calendar event dynamically from config.json.

## 8. SECTION 5 — INTERACTIVE GIFT BOXES

Create an innovative gift experience.

Display 3D animated gift boxes with ribbons and glowing golden borders.

Each gift box should have a different surprise.

Gift Box 1: "A Little Surprise"
On clicking, open the box with a 3D animation and reveal a beautiful birthday message.

Gift Box 2: "A Special Wish"
On clicking, reveal an animated greeting with floating hearts and stars.

Gift Box 3: "One More Surprise!"
On clicking, trigger a confetti explosion and display a special message.

Gift Box 4: "Your Secret Mission"
Reveal a playful challenge for the guest:
"Your mission: Arrive with your biggest smile and your best dance moves!"

Requirements:
- Each box should have an independent opening animation.
- Boxes should not open automatically.
- Include a glowing hover effect.
- Show a small "Tap to Open" label.
- Ensure touch-friendly interaction on mobile.
- Add a replay option to view the surprise again.

## 9. SECTION 6 — PHOTO GALLERY

Create a premium photo gallery.

Include:
- Birthday memories.
- Childhood photos.
- Recent pictures.
- Beautiful moments.

Design:
- Masonry grid layout.
- Smooth hover animations.
- Click-to-expand lightbox.
- Image transition effects.

Use configurable image paths in config.json.

If no images are provided, display elegant placeholder illustrations rather than broken images.

## 10. SECTION 7 — RSVP CONFIRMATION

Create a beautiful RSVP section.

Headline:

"Will You Be Joining the Celebration?"

Fields:
- Guest Name
- Number of Guests
- Attendance: Yes / No / Maybe
- Optional Message

Button:

"CONFIRM MY PRESENCE"

After submission:
- Display a beautiful confirmation animation.
- Show the configured confirmation message.
- Prevent accidental duplicate submissions.
- Validate all required fields.

Keep RSVP integration modular so it can later connect to Google Sheets, Firebase, or a backend API.

Do not pretend to save RSVP responses if no backend is configured.

## 11. SECTION 8 — LOCATION AND VENUE

Create an elegant venue section.

Include:
- Venue name.
- Address.
- Embedded map if configured.
- Google Maps navigation.
- Parking details.

Add a large button:

"TAKE ME TO THE PARTY!"

Open the configured Google Maps location in a new tab.

## 12. SECTION 9 — FINAL BIRTHDAY MESSAGE

Create an emotional and beautiful closing section.

Display:

"THE BEST GIFT IS YOUR PRESENCE."

"Life is made beautiful by the people we share it with. Let's make this birthday another unforgettable memory together."

"Looking Forward to Celebrating With You!"

Add:
- Floating golden particles.
- Animated birthday cake.
- Subtle fireworks.
- Beautiful closing typography.

## 13. INNOVATIVE FEATURES

Implement these additional creative ideas:

1. **Surprise Reveal:** Visitors must open the envelope before viewing the invitation.

2. **Music Toggle:** Add an elegant music control with mute/unmute. Music must start only after user interaction.

3. **Birthday Fireworks:** Trigger a subtle fireworks animation when the invitation opens.

4. **Digital Scratch Card:** Create a scratch-to-reveal birthday message.

5. **Secret Birthday Message:** Add a hidden message that appears after completing a small interaction.

6. **Share Invitation:** Add WhatsApp sharing with a prefilled birthday invitation message and the website URL.

7. **Add to Calendar:** Generate a downloadable ICS event file and Google Calendar link.

8. **Personalized Welcome:** Allow a guest to enter their name and display "Dear [Guest Name], You're Invited!"

9. **Surprise Confetti:** Trigger confetti on important interactions.

10. **Back-to-Top Animation:** Smooth navigation between sections.

## 14. PERFORMANCE AND RESPONSIVENESS

- Mobile-first design.
- No horizontal scrolling.
- Smooth 60fps animations where possible.
- Respect prefers-reduced-motion.
- Optimize image sizes.
- Lazy-load gallery images.
- Avoid unnecessarily large JavaScript libraries.
- Ensure all buttons work.
- Ensure keyboard accessibility.
- Ensure sufficient color contrast.

## 15. FINAL DELIVERABLES

Generate a complete working project with this structure:

birthday-invitation/
│
├── index.html
├── config.json
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   ├── countdown.js
│   ├── invitation.js
│   ├── gifts.js
│   ├── rsvp.js
│   └── effects.js
│
├── assets/
│   ├── images/
│   ├── music/
│   └── icons/
│
└── README.md

The final output must be a fully functional website, not just a visual mockup.

All event information must be editable from config.json without modifying the source code.

Prioritize visual excellence, smooth animations, premium aesthetics, and an unforgettable guest experience.

Make the website look like a professionally designed premium digital invitation that someone would genuinely love to receive.

## INTERACTIVE 3D GIFT BOXES — BIRTHDAY INVITATION REVEAL

Create an exceptionally beautiful, interactive 3D gift box experience that reveals the birthday event information.

IMPORTANT: Do not display the date, time, and venue immediately. Hide these details inside individual interactive gift boxes.

The visitor must click each gift box to discover the information.

### 1. GIFT BOX DESIGN

Display four beautifully designed 3D gift boxes in the center of the screen.

Design requirements:
- Premium metallic golden wrapping paper.
- Beautiful satin ribbons and decorative bows.
- Different elegant colors for each gift box.
- Realistic 3D appearance with depth and shadows.
- Glowing golden borders.
- Floating animation when idle.
- Gentle rotation and hover effects.
- Animated sparkles around each gift.
- Beautiful birthday-themed background.
- Floating balloons in different colors.
- Subtle golden glitter particles.

Add this heading:

"UNWRAP YOUR BIRTHDAY SURPRISES!"

Subtitle:

"Four little gifts, four special surprises. Click each box to discover something magical!"

Each gift box must display:
"CLICK TO OPEN"

### 2. GIFT BOX 1 — DISCOVER THE DATE

Gift box appearance:
- Royal golden wrapping.
- Red satin ribbon.
- Beautiful golden bow.

On clicking:

1. The gift box should slightly shake.
2. The ribbon should unwrap and fly away.
3. The lid should open with a realistic 3D animation.
4. Golden sparkles should burst from inside.
5. Colorful balloons should float upwards.
6. Confetti should explode around the box.
7. A glowing birthday calendar should emerge.

Display:

"WHEN IS THE CELEBRATION?"

[EVENT DATE FROM CONFIGURATION JSON]

[DAY OF THE WEEK]

Example:

"25 JANUARY 2027"

"MONDAY"

Add a beautiful animated calendar illustration.

### 3. GIFT BOX 2 — DISCOVER THE TIME

Gift box appearance:
- Royal purple wrapping.
- Golden satin ribbon.
- Shining decorative bow.

On clicking:

1. Animate the box opening.
2. Release floating golden particles.
3. Show a beautiful animated clock emerging from the box.
4. Animate the clock hands.
5. Display the celebration timing with a glowing effect.
6. Release floating balloons and sparkling stars.

Display:

"WHEN SHOULD YOU ARRIVE?"

[START TIME FROM CONFIGURATION]

"UNTIL [END TIME]"

Example:

"6:00 PM ONWARDS"

"CELEBRATION UNTIL 10:00 PM"

Add a premium animated clock illustration.

### 4. GIFT BOX 3 — DISCOVER THE VENUE

Gift box appearance:
- Midnight blue wrapping.
- Champagne-gold ribbon.
- Premium decorative bow.

On clicking:

1. Animate the gift box opening.
2. Release sparkling particles.
3. A miniature 3D location pin should rise from the box.
4. Show an animated map illustration.
5. Add flying golden stars and balloons.
6. Reveal the complete venue details.

Display:

"WHERE ARE WE CELEBRATING?"

[VENUE NAME FROM CONFIGURATION]

[COMPLETE VENUE ADDRESS]

Add two buttons:

"GET DIRECTIONS"

"OPEN GOOGLE MAPS"

Both buttons must use the configured Google Maps URL.

### 5. GIFT BOX 4 — THE FINAL SURPRISE

Gift box appearance:
- Rose-gold wrapping.
- Pink satin ribbon.
- Beautiful glowing bow.

On clicking:

1. The gift box should shake excitedly.
2. The lid opens with a dramatic 3D animation.
3. Colorful balloons fly out.
4. Confetti bursts across the entire screen.
5. Golden fireworks appear in the background.
6. Display a beautiful birthday invitation message.

Display:

"THE MOST IMPORTANT THING..."

"YOUR PRESENCE IS THE GREATEST GIFT!"

"We cannot wait to celebrate this special day with you!"

Add a beautiful animated birthday cake with candles.

### 6. ADVANCED ANIMATION REQUIREMENTS

All gift boxes must have realistic interactive animations.

Implement:

- 3D box opening using CSS perspective and transforms.
- Lid rotation around a realistic hinge.
- Ribbon unwrapping animation.
- Floating balloons with different speeds.
- Golden glitter particles.
- Confetti explosions.
- Sparkling star effects.
- Glowing light emerging from inside the boxes.
- Floating information cards.
- Smooth fade-in and scale-up animations.
- Subtle background fireworks.
- Sound effects when boxes open.

Use CSS animations, SVG, Canvas particles, or lightweight JavaScript libraries where appropriate.

IMPORTANT:
- Every box must open independently.
- Opening one box must not automatically open the others.
- Once opened, show its revealed information.
- Provide a REPLAY SURPRISE option.
- Add a beautiful OPEN ALL GIFTS button.
- Prevent animations from becoming too heavy on mobile.
- Respect reduced-motion accessibility preferences.

### 7. BIRTHDAY CELEBRATION ATMOSPHERE

Throughout the gift box section, create a magical birthday environment.

Background:
- Midnight purple gradient.
- Glowing golden lights.
- Floating stars.
- Subtle glitter.
- Animated colorful balloons.
- Golden particles moving slowly.

When any gift box opens:
- Trigger a fresh confetti burst.
- Release 5–10 colorful balloons.
- Add a sparkle explosion.
- Play a short celebration sound if music is enabled.

Add an elegant floating music toggle.

### 8. DYNAMIC CONFIGURATION INTEGRATION

All gift box information must come from config.json.

Use:

{
  "giftBoxes": [
    {
      "id": "date",
      "title": "Discover the Date",
      "revealTitle": "When is the celebration?",
      "type": "date",
      "enabled": true
    },
    {
      "id": "time",
      "title": "Discover the Time",
      "revealTitle": "When should you arrive?",
      "type": "time",
      "enabled": true
    },
    {
      "id": "venue",
      "title": "Discover the Venue",
      "revealTitle": "Where are we celebrating?",
      "type": "venue",
      "enabled": true
    },
    {
      "id": "surprise",
      "title": "The Final Surprise",
      "revealTitle": "Your presence is the greatest gift!",
      "type": "message",
      "message": "We cannot wait to celebrate with you!",
      "enabled": true
    }
  ]
}

The date, time, venue name, and venue address must always be read from the main event and venue configuration.

Do not duplicate event information inside the giftBoxes configuration.

### 9. FINAL VISUAL EXPECTATION

The final result should look like a luxury 3D birthday invitation experience.

The gift boxes should look realistic, attractive, and premium.

The opening animations should feel magical, joyful, and satisfying.

The website should make every visitor curious to open all four gifts.

Do not use simple flat rectangles as gift boxes. Build visually convincing 3D gift boxes with ribbons, bows, shadows, perspective, and animated opening lids.

Prioritize:
1. Beautiful 3D gift box design.
2. Realistic opening animations.
3. Spectacular balloons and confetti.
4. Premium information reveal cards.
5. Smooth mobile interactions.
6. Excellent visual polish.