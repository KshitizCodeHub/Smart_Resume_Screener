# 🎬 2-Minute Website Demo Video Script

## Smart Resume Screener - Backend Walkthrough

**Duration**: ~2 minutes  
**Tone**: Professional yet conversational  
**Visuals**: Live website demonstration

---

## 📝 SCRIPT

### [0:00-0:15] OPENING (15 seconds)

**[Show homepage]**

> "Welcome to Smart Resume Screener - an AI-powered recruitment platform that revolutionizes how companies match candidates to job positions. Let me show you what's happening behind the scenes."

---

### [0:15-0:45] RESUME UPLOAD & PROCESSING (30 seconds)

**[Click "Upload Resume" button, select a PDF/DOCX file]**

> "When I upload a resume here, the backend immediately springs into action. Our FastAPI server receives the file and passes it to our document parser, which supports both PDF and DOCX formats."

**[Show upload success, navigate to Resumes page]**

> "Within seconds, the system extracts the candidate's name, email, phone number, and most importantly - their skills. Behind the scenes, our Python service uses PyPDF2 and pdfplumber for PDFs, and python-docx for Word documents."

**[Show extracted resume details]**

> "All this data is then stored in our MongoDB database using async operations for maximum performance."

---

### [0:45-1:15] JOB MATCHING WITH AI (30 seconds)

**[Navigate to Jobs page, click "Match Resumes" for a job]**

> "Now here's where the magic happens. When I click 'Match Resumes' for this Software Engineer position, our backend makes a call to Google's Gemini 1.5 Pro AI model."

**[Show matching in progress, then results appear]**

> "The AI doesn't just do keyword matching - it performs semantic analysis. It understands that 'React' relates to 'frontend development', and 'MongoDB' connects to 'NoSQL databases'. This gives us intelligent match scores, not just simple word counting."

**[Show match details with score]**

> "Each candidate gets a match percentage based on how well their skills align with the job requirements. The system also generates detailed explanations for each match."

---

### [1:15-1:45] REAL-TIME ANALYTICS (30 seconds)

**[Navigate to Analytics Dashboard]**

> "The Analytics Dashboard pulls real-time data from MongoDB. These charts are generated using Chart.js and show us resume distribution over time, top skills in our database, and job matching statistics."

**[Hover over charts, show theme toggle]**

> "Everything updates dynamically through our REST API. We have 14 different endpoints handling operations like uploads, searches, matches, and deletions. And yes - dark mode is included because developers love dark mode!"

**[Toggle dark/light theme]**

---

### [1:45-2:00] CLOSING (15 seconds)

**[Show API documentation page at /docs]**

> "The entire backend is built with Python FastAPI, MongoDB for data storage, and Google Gemini for AI intelligence. Every endpoint is automatically documented, tested, and ready for production."

**[Return to homepage]**

> "Smart Resume Screener - where AI meets recruitment efficiency. Thanks for watching!"

---

## 🎯 KEY POINTS TO EMPHASIZE

### Technical Highlights
✅ **FastAPI** - Modern, high-performance Python framework  
✅ **MongoDB** - NoSQL database with async operations  
✅ **Gemini AI** - Advanced semantic matching (not just keywords)  
✅ **Document Parsing** - Supports PDF and DOCX  
✅ **Real-time Analytics** - Live data visualization  
✅ **RESTful API** - 14 well-documented endpoints

### Visual Cues
- 📄 **Resume upload** → Show file being selected
- 🔄 **Processing** → Show loading/success states
- 🤖 **AI matching** → Show match scores appearing
- 📊 **Analytics** → Hover over interactive charts
- 🌓 **Theme toggle** → Switch between light/dark
- 📚 **API docs** → Quick flash of /docs page

---

## 🎬 FILMING TIPS

### Before Recording
1. ✅ Clear browser cache for clean demo
2. ✅ Prepare sample resume (PDF/DOCX) ready to upload
3. ✅ Have 2-3 jobs already created
4. ✅ Start in light mode (toggle to dark during demo)
5. ✅ Close unnecessary browser tabs
6. ✅ Set zoom to 100% for clarity

### During Recording
1. 🎯 **Speak clearly** and at moderate pace
2. 🖱️ **Smooth cursor movements** - no rushing
3. ⏸️ **Brief pauses** after each major action
4. 📱 **Show mobile responsiveness** (optional, adds 15s)
5. 🔊 **Background music** - soft, professional (optional)

### After Upload Action
- Show notification/success message
- Wait 1-2 seconds for effect
- Then navigate to next section

### After Matching
- Let match scores animate in
- Briefly scroll through results
- Click one to show details

---

## ⏱️ TIMING BREAKDOWN

| Section | Time | Action |
|---------|------|--------|
| Opening | 0:00-0:15 | Introduction |
| Upload Demo | 0:15-0:30 | Upload & processing |
| View Resume | 0:30-0:45 | Show extracted data |
| AI Matching | 0:45-1:00 | Trigger match process |
| Match Results | 1:00-1:15 | Show scores & details |
| Analytics | 1:15-1:30 | Dashboard overview |
| Theme Toggle | 1:30-1:45 | UI features |
| Closing | 1:45-2:00 | Wrap up |

---

## 📝 ALTERNATIVE SHORTER VERSION (90 seconds)

If you need to cut 30 seconds, use this condensed script:

### [0:00-0:10] OPENING
> "Smart Resume Screener uses AI to match candidates to jobs. Let me show you how."

### [0:10-0:35] UPLOAD & MATCH
> "I upload a resume - the backend extracts all details using Python parsers and stores it in MongoDB. Then when I match it against a job, Google Gemini AI analyzes the semantic fit, not just keywords."

### [0:35-0:55] RESULTS & ANALYTICS
> "We get intelligent match scores with explanations. The dashboard shows real-time analytics powered by our FastAPI backend with 14 REST endpoints."

### [0:55-1:30] CLOSING
> "Everything is documented, tested, and production-ready. AI-powered recruitment made simple."

---

## 🎥 BACKUP TALKING POINTS

If you need to fill time or elaborate:

**About the Tech Stack:**
> "We chose FastAPI for its speed and automatic API documentation. MongoDB gives us flexible schemas perfect for varying resume formats. And Gemini 1.5 Pro provides state-of-the-art language understanding."

**About Async Operations:**
> "Every database operation is asynchronous, meaning the server can handle multiple requests simultaneously without blocking."

**About Security:**
> "All file uploads are validated, API endpoints have proper error handling, and environment variables keep sensitive data secure."

**About Scalability:**
> "This architecture is Docker-ready and can be deployed on AWS, Azure, Railway, or any cloud platform in minutes."

---

## 📊 SCREEN RECORDING CHECKLIST

### ✅ Pre-Recording
- [ ] Application running on localhost:8000
- [ ] MongoDB connected and running
- [ ] Sample resume file ready (Desktop/Downloads)
- [ ] 2-3 jobs already created in system
- [ ] Browser at 100% zoom
- [ ] Clear browser history/cache
- [ ] Close unnecessary applications
- [ ] Microphone tested
- [ ] Screen recorder ready (OBS, Camtasia, etc.)

### ✅ During Recording
- [ ] Open homepage (localhost:8000)
- [ ] Navigate smoothly between pages
- [ ] Upload resume successfully
- [ ] View extracted data
- [ ] Trigger AI matching
- [ ] Show match results
- [ ] Display analytics
- [ ] Toggle theme
- [ ] Flash API docs (/docs)

### ✅ Post-Recording
- [ ] Review for any errors/glitches
- [ ] Add subtle background music
- [ ] Add text overlays (optional):
  - "FastAPI Backend"
  - "MongoDB Database"
  - "Gemini AI"
  - "Real-time Analytics"
- [ ] Add captions (accessibility)
- [ ] Export in 1080p

---

## 🎬 FINAL TOUCHES

### Add Text Overlays (Optional)
**At 0:15**: "📄 Multi-format Document Parsing"  
**At 0:45**: "🤖 Google Gemini AI - Semantic Matching"  
**At 1:15**: "📊 Real-time Analytics Dashboard"  
**At 1:45**: "⚡ Built with FastAPI + MongoDB"

### Background Music Suggestions
- Upbeat corporate music (low volume)
- Tech/startup vibes
- Keep it subtle - your voice is primary

### Call to Action (End Screen)
```
Smart Resume Screener
⭐ GitHub: [Your Repo Link]
🌐 Live Demo: [Deployment URL]
📧 Contact: [Your Email]
```

---

## 📱 BONUS: 30-Second SHORT Version

For social media (Instagram/TikTok/YouTube Shorts):

> "AI-powered resume screening in action! Upload a resume → AI extracts skills → Match against jobs → Get intelligent scores. Built with Python FastAPI and Google Gemini AI. Full stack, production-ready, open source. Link in bio! 🚀"

**Visuals**: Fast cuts between upload, matching, results (3-4 seconds each)

---

<div align="center">

# 🎬 Ready to Record!

**Good luck with your video!** 🎥  
**Show your project to the world!** 🌟

</div>
