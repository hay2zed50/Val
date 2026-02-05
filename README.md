# Valentine's Day Proposal Web App 💖

A beautiful, interactive web application to propose to your wife to be your Valentine.

## **Features**

- ❤️ Romantic design with heart animations
- ⏳ Countdown to Valentine's Day
- 💌 Personal love letter section
- 📸 Memory gallery (add your own photos)
- 💝 Interactive proposal with fun "No" button behavior
- 🎉 Celebration modal with confetti
- 🎵 Romantic background music
- 📱 Fully responsive design
- ✨ Sparkle effects and animations

## **How to Use**

### **1. Personalize the App**

Before deploying, make these personalizations:

#### **A. Update Personal Information**
- In `index.html`, change `[Your Name Here]` to your actual name
- Modify the love letter text in the `.message` section
- Update the "10 Reasons I Love You" with your personal reasons

#### **B. Add Your Photos**
Replace the photo placeholders in the memory gallery with your actual photos:

```html
<!-- Replace this: -->
<div class="photo" style="background-color: #ffcccc;">
    <i class="fas fa-heart photo-placeholder"></i>
    <p class="photo-label">Our First Date</p>
</div>

<!-- With this: -->
<div class="photo" style="background-image: url('images/our-first-date.jpg'); background-size: cover;">
    <p class="photo-label">Our First Date</p>
</div>