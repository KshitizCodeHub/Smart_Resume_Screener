# 🧪 Smart Resume Screener - Testing Guide

## ✅ Server Status: RUNNING
- **Backend**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs
- **Status**: ✅ Connected to MongoDB

---

## 📋 Testing Checklist

### **Test 1: Upload a Resume** 📄

1. **Go to the Upload Tab** (should be active by default)
2. **Test File Upload**:
   - Try dragging and dropping a PDF, DOCX, or TXT file
   - Or click the upload area to browse
   - **Expected Result**: 
     - Loading spinner appears
     - Success message: "✓ Resume uploaded and analyzed successfully"
     - Green toast notification: "Resume uploaded successfully!"

3. **Verify Extraction**:
   - Go to Dashboard tab
   - Check that the resume appears in the list
   - Verify extracted information:
     - Candidate name
     - Email address
     - Skills tags
     - Upload date

4. **Click on the Resume Card**:
   - Should open a modal with full details
   - Verify all extracted data:
     - Name, email, phone
     - Skills list
     - Experience (if any)
     - Education (if any)

---

### **Test 2: Create a Job Description** 💼

1. **Stay on the Upload Tab**
2. **Scroll Down to "Add Job Description"**
3. **Fill in the Form**:
   - Job Title: e.g., "Senior Python Developer"
   - Job Description: Paste or type a job description
   - Example:
     ```
     We are looking for a Senior Python Developer with:
     - 5+ years of Python experience
     - Experience with FastAPI or Django
     - Strong knowledge of async programming
     - Experience with MongoDB or PostgreSQL
     - Familiarity with LangChain and LLM integration
     - Good communication skills
     ```

4. **Click "Create Job"**
   - **Expected Result**:
     - Success message: "✓ Job description created successfully"
     - Green toast: "Job created successfully!"
     - Form clears

5. **Verify Job Creation**:
   - Go to Dashboard tab
   - Check that the job appears in the jobs list
   - Verify job title and description preview

---

### **Test 3: Match Resumes with Job** 🎯

1. **Go to the Match Tab**
2. **Select a Job**:
   - Open the dropdown
   - Select the job you created
   - "Start Matching" button should become enabled

3. **Click "Start Matching"**:
   - **Expected Result**:
     - Progress indicator appears: "Matching resumes with job..."
     - Takes a few seconds (AI processing)
     - Results table appears with:
       - Candidate names
       - Match scores (1-10 scale)
       - Score badges (color-coded: green=high, yellow=medium, red=low)
       - Justification preview

4. **Review Match Results**:
   - Scores should be between 1-10
   - High scores (7-10) = green badge
   - Medium scores (5-6) = yellow badge
   - Low scores (1-4) = red badge

5. **Click "Details" Button**:
   - Expandable row should open showing:
     - ✅ **Matching Points**: What fits the job
     - ⭐ **Strengths**: Candidate's strong points
     - ⚠️ **Missing Qualifications**: What's lacking
     - 💬 **Full Justification**: Complete AI analysis

---

### **Test 4: Dashboard Management** 📊

1. **Go to Dashboard Tab**
2. **Test Resume Viewing**:
   - Click on any resume card
   - Modal should open with full details
   - Click outside modal or press X to close

3. **Test Resume Deletion**:
   - Click the "Delete" button on a resume card
   - Confirm the deletion prompt
   - **Expected Result**:
     - Resume removed from list
     - Toast notification: "Resume deleted"

4. **Test Job Deletion**:
   - Click the "Delete" button on a job card
   - Confirm the deletion prompt
   - **Expected Result**:
     - Job removed from list
     - Toast notification: "Job deleted"

---

### **Test 5: Error Handling** ⚠️

1. **Invalid File Upload**:
   - Try uploading a non-supported file (e.g., .png, .jpg)
   - **Expected**: Error toast: "Please upload PDF, DOCX, or TXT file"

2. **Large File Upload**:
   - Try uploading a file > 10MB
   - **Expected**: Error toast: "File size must be less than 10MB"

3. **Empty Job Form**:
   - Try creating a job without filling fields
   - **Expected**: Error toast: "Please fill in all fields"

4. **Match Without Selection**:
   - Go to Match tab with no job selected
   - **Expected**: "Start Matching" button stays disabled

---

### **Test 6: UI/UX Features** 🎨

1. **Tab Switching**:
   - Click through all three tabs
   - Each should load properly with content
   - Active tab should be highlighted

2. **Responsive Design**:
   - Resize browser window
   - Layout should adapt gracefully
   - Mobile view should work

3. **Animations**:
   - Watch for smooth transitions
   - Loading spinners should animate
   - Toast notifications should slide in

4. **Hover Effects**:
   - Hover over cards and buttons
   - Should see subtle elevation changes
   - Cursor should change to pointer on clickable items

---

## 🧪 Sample Test Data

### Sample Resume Content (TXT format):
```
John Doe
Email: john.doe@email.com
Phone: (555) 123-4567

SUMMARY
Senior Python Developer with 7 years of experience in web development, 
API design, and machine learning integration.

SKILLS
Python, FastAPI, Django, MongoDB, PostgreSQL, Docker, AWS, LangChain, 
OpenAI API, React, Git, REST APIs, Async Programming

EXPERIENCE
Senior Backend Developer | Tech Corp | 2020-Present
- Built scalable APIs using FastAPI and MongoDB
- Integrated LLM services using LangChain
- Implemented async job processing systems

Python Developer | StartupXYZ | 2018-2020
- Developed Django web applications
- Managed PostgreSQL databases
- Led team of 3 developers

EDUCATION
BS Computer Science | University of Technology | 2018
```

### Sample Job Description:
```
Title: Senior Python Developer

Description:
We are seeking a talented Senior Python Developer to join our AI team.

Requirements:
- 5+ years of Python development experience
- Strong experience with FastAPI or Flask
- Database experience (MongoDB, PostgreSQL)
- Experience with LangChain or similar LLM frameworks
- Knowledge of async programming patterns
- Experience with cloud platforms (AWS, Azure, or GCP)
- Strong problem-solving skills
- Excellent communication abilities

Nice to have:
- Experience with machine learning
- React or frontend development
- DevOps/Docker knowledge
```

---

## 🔍 What to Look For

### ✅ Good Signs:
- Smooth animations and transitions
- Quick response times
- Clear success/error messages
- Accurate data extraction
- Reasonable match scores (relevant candidates score higher)
- Detailed AI justifications

### ⚠️ Potential Issues:
- Long loading times (could indicate API rate limits)
- Inaccurate extraction (might need prompt tuning)
- Inconsistent scores (could need prompt optimization)
- UI glitches or broken layouts

---

## 🐛 Reporting Issues

If you encounter any issues, check:
1. **Browser Console** (F12) for JavaScript errors
2. **Terminal Output** for Python/API errors
3. **Network Tab** (F12) for failed API calls

Common issues:
- **MongoDB connection lost**: Restart server
- **API key errors**: Check `.env` file
- **File not parsing**: Try different file format
- **Slow matching**: Gemini API rate limits (normal)

---

## 📊 Expected Performance

- **Resume Upload**: 2-5 seconds (includes AI extraction)
- **Job Creation**: 1-2 seconds
- **Matching**: 5-15 seconds (depends on number of resumes)
- **Dashboard Load**: < 1 second
- **Delete Operations**: < 1 second

---

## 🎯 Success Criteria

The application is working correctly if:
- ✅ All uploads succeed without errors
- ✅ Data extraction captures key information
- ✅ Match scores make logical sense
- ✅ UI is responsive and smooth
- ✅ No JavaScript console errors
- ✅ All CRUD operations work
- ✅ MongoDB stores data persistently

---

## 🚀 Next Steps After Testing

Once testing is complete:
1. Note any issues or improvements needed
2. Proceed to **Phase 4**: LLM Optimization & Prompt Engineering
3. Implement fixes and enhancements
4. Move to **Phase 5**: Comprehensive Testing & QA

---

**Happy Testing! 🧪✨**

*If everything works as expected, we can proceed to optimize the AI prompts for even better matching accuracy!*
