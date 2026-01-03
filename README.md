# 🔒 Cyber Awareness Portal

An interactive educational website designed to teach people about cyber crimes, scams, and online safety through real-life examples, simulations, and quizzes.

## 📋 Project Overview

This website replicates cyber awareness campaigns run by governments and banks, providing:
- **Real-life cyber crime examples** with detailed explanations
- **Interactive scam simulations** to practice identifying threats
- **Comprehensive safety tips** for staying protected online
- **Knowledge quiz** to test cyber awareness
- **Reporting guide** with official helpline numbers

## 🎯 Website Sections

### 1. **Home Page** (index.html)
- Hero section with compelling call-to-action
- Overview of cyber threats and statistics
- Quick links to all major sections
- Engaging visuals and animations

### 2. **Cyber Crimes** (cybercrime.html)
- 12 different types of cyber crimes explained
- Real-world examples for each type
- Red flags to watch out for
- How each scam typically works

### 3. **Scam Demo** (scam-demo.html)
- 6 interactive scam scenarios
- Realistic fake messages, emails, and calls
- Test your ability to spot scams
- Instant feedback on your choices
- Educational explanations for each scenario

### 4. **Safety Tips** (tips.html)
- Essential security rules
- Password best practices
- Social media safety guidelines
- Online shopping protection
- Mobile device security
- Important emergency contacts

### 5. **Quiz** (quiz.html)
- 10 multiple-choice questions
- Tests knowledge of cyber security
- Instant scoring and feedback
- Personalized recommendations based on results

### 6. **Report Cyber Crime** (report.html)
- Step-by-step reporting guide
- National helpline: **1930**
- Online portal: **cybercrime.gov.in**
- What to do immediately after an incident
- Information to collect for reporting

## 🎨 Design Features

- **Security-Tech Aesthetic**: Dark theme with striking accent colors
- **Bold Typography**: Custom fonts (Syne & Space Mono) for modern look
- **Smooth Animations**: Engaging transitions and hover effects
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile
- **Interactive Elements**: Clickable scenarios, quizzes, and demos
- **Accessibility**: Keyboard navigation and screen reader friendly

## 🛠️ Technologies Used

- **HTML5**: Structure and semantic markup
- **CSS3**: Modern styling with animations and gradients
- **JavaScript**: Interactive functionality and quiz logic
- **Google Fonts**: Custom typography
- **Responsive Design**: Mobile-first approach

## 📁 File Structure

```
cyber_awareness_website/
│
├── index.html              # Home page
├── cybercrime.html         # Types of cyber crimes
├── scam-demo.html          # Interactive scam simulations
├── tips.html               # Safety tips and guidelines
├── quiz.html               # Knowledge assessment quiz
├── report.html             # How to report cyber crimes
│
├── css/
│   └── style.css           # All styling and animations
│
├── js/
│   └── script.js           # Interactive functionality
│
└── images/                 # (Optional) For future assets
```

## 🚀 How to Run

### Option 1: Direct Opening
1. Download/extract all files maintaining the folder structure
2. Double-click `index.html` to open in your default browser
3. Navigate through the website using the menu

### Option 2: Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 🎪 Stall Demo Setup Guide

### Physical Setup
1. **Equipment Needed**:
   - Laptop/Computer with website loaded
   - Large monitor/projector (optional but recommended)
   - QR code display (printed poster)
   - Informational posters about cyber crimes
   - Feedback forms/register

2. **QR Code Creation**:
   - Upload website to free hosting (GitHub Pages, Netlify, Vercel)
   - Generate QR code linking to the hosted site
   - Print large QR code poster (A3 or A4 size)
   - Add text: "Scan to Test Your Cyber Awareness!"

### Visitor Engagement Flow

**Step 1: Attraction (30 seconds)**
- Display eye-catching posters with real scam examples
- Use tagline: "Have YOU ever received a suspicious message?"
- Show live scam demo on screen

**Step 2: Introduction (1 minute)**
- Briefly explain: "Cyber crimes are increasing daily"
- Share a shocking statistic
- Invite them to try the interactive demo

**Step 3: Interactive Demo (3-5 minutes)**
- Let visitor try scam simulator
- Guide them through 2-3 scenarios
- Ask: "Would you have clicked this link?"
- Discuss their choices

**Step 4: Quiz Challenge (3-5 minutes)**
- Invite them to take the quiz
- Make it competitive: "Can you score 8/10?"
- Show results and discuss mistakes

**Step 5: Key Takeaways (1 minute)**
- Share top 3 safety tips
- Give them the helpline number: **1930**
- Show how to report on cybercrime.gov.in

**Step 6: Follow-up**
- Ask them to scan QR code for later reference
- Request feedback
- Encourage sharing with family

### Talking Points for Demonstrators

**Opening Lines**:
- "Did you know cyber crime has increased by 300% in the last 5 years?"
- "Have you or anyone you know received a suspicious call or message?"
- "Would you like to test if you can spot a scam?"

**During Demo**:
- "Look at this message - does anything seem suspicious?"
- "Notice the URL - it's not the real bank website"
- "This is how millions are scammed every day"

**Common Questions to Prepare For**:
1. **Q: Is OTP sharing really that dangerous?**
   A: Yes! OTP is like your digital signature. Sharing it allows anyone to authorize transactions.

2. **Q: How do I know if a website is safe?**
   A: Check for "https://", padlock icon, and verify the exact URL spelling.

3. **Q: What if I already fell for a scam?**
   A: Immediately call 1930, inform your bank, and file a complaint at cybercrime.gov.in

4. **Q: Are these scams really common?**
   A: Absolutely! Thousands of cases are reported daily in India alone.

### Interactive Activities

**Activity 1: Spot the Scam**
- Show real scam message on screen
- Ask audience to identify red flags
- Discuss as a group

**Activity 2: Password Challenge**
- Ask visitors to create a "strong" password
- Check it against common patterns
- Teach password best practices

**Activity 3: Quiz Competition**
- Multiple visitors take quiz simultaneously
- Highest score wins a small prize
- Creates engagement and buzz

### Promotional Material

**Poster Headlines**:
- "🚨 ₹1000 Crores Lost to Cyber Fraud Last Year"
- "Can YOU Spot a Scam? Test Yourself!"
- "One Click Can Cost You Lakhs"
- "Protect Your Family from Cyber Criminals"

**Flyer Content**:
- QR code prominently displayed
- Top 5 cyber safety tips
- Emergency helpline: 1930
- Website URL (if hosted online)

## 📱 QR Code Setup

### Free Hosting Options
1. **GitHub Pages** (Recommended):
   ```bash
   # Create a GitHub account
   # Upload files to repository
   # Enable GitHub Pages in settings
   # Get URL: username.github.io/repo-name
   ```

2. **Netlify** (Easiest):
   - Drag and drop folder to netlify.com
   - Get instant URL
   - Generate QR code

3. **Vercel**:
   - Import project
   - Deploy automatically
   - Get production URL

### QR Code Generators
- qr-code-generator.com
- qrcode-monkey.com
- goqr.me

## 🎯 Learning Outcomes

After using this website, visitors will be able to:
- ✅ Identify common cyber scams and phishing attempts
- ✅ Understand the importance of OTP security
- ✅ Create strong, secure passwords
- ✅ Recognize red flags in suspicious communications
- ✅ Know how to report cyber crimes properly
- ✅ Implement basic cyber hygiene practices

## 📊 Success Metrics for Stall

Track these to measure impact:
- Number of visitors who took the quiz
- Average quiz scores
- Number of QR code scans
- Feedback ratings
- Most commonly missed quiz questions
- Most eye-opening scam scenarios

## 🔧 Customization

### To Change Colors:
Edit CSS variables in `style.css`:
```css
:root {
  --primary: #FF2E63;        /* Main accent color */
  --secondary: #08D9D6;      /* Secondary accent */
  --dark: #0A0E27;          /* Background */
  --warning: #FFB800;        /* Alerts */
}
```

### To Add More Scenarios:
Follow the pattern in `scam-demo.html` and add result logic in the inline script.

### To Modify Quiz Questions:
Edit the questions in `quiz.html` and adjust the scoring logic.

## 📞 Important Contacts

- **National Cyber Crime Helpline**: 1930 (24/7 toll-free)
- **Online Reporting**: cybercrime.gov.in
- **Email**: complaints@cybercrime.gov.in
- **Emergency Police**: 100
- **Women Helpline**: 1091
- **Child Helpline**: 1098

## 🤝 Contributing

This is an educational project. Feel free to:
- Add more scam scenarios
- Improve the quiz questions
- Enhance the design
- Add multilingual support
- Create additional interactive features

## ⚠️ Disclaimer

This is an educational project designed to raise awareness about cyber crimes. All scam scenarios presented are fictional recreations based on common fraud patterns. The information provided is for educational purposes only.

## 📝 Credits

- Design inspired by modern security awareness campaigns
- Information sourced from official government cyber security resources
- No copyright infringement intended - all content is educational

## 🌟 Tips for Maximum Impact

1. **Make it Personal**: Share real stories of how cyber fraud affected people
2. **Create Urgency**: Emphasize that anyone can be a victim
3. **Keep it Simple**: Avoid technical jargon
4. **Be Interactive**: Don't just lecture - involve the audience
5. **Follow Up**: Encourage visitors to share with family and friends

---

## 📧 Support

For questions about this project or suggestions for improvement, feel free to reach out or contribute to the codebase.

**Remember**: Cyber awareness is not just about knowledge - it's about building habits. Every person you educate can potentially save themselves and others from becoming victims.

---

**🔒 Stay Safe, Stay Aware! 🔒**