SANThOSHKUMAR M — PORTFOLIO WEBSITE

FILES
- index.html  : website content and sections
- style.css   : light theme, layout, responsive styling and animations
- script.js   : menu, scroll progress, reveal animations and navigation

HOW TO RUN
1. Extract the ZIP file.
2. Open the extracted folder in Visual Studio Code.
3. Open index.html.
4. Right-click inside the editor and choose "Open with Live Server" (if the Live Server extension is installed).
   OR double-click index.html in File Explorer to open it in your browser.

PROFILE PHOTO
The profile area currently uses an initials placeholder (SM). To add your photo:
1. Put your photo in this folder and name it profile.jpg.
2. In index.html, find:
   <div class="avatar" aria-label="Profile photo placeholder">
3. Replace that whole div with:
   <div class="avatar"><img src="profile.jpg" alt="Santhoshkumar M"></div>
4. Add this to style.css:
   .avatar img { width:100%; height:100%; object-fit:cover; border-radius:50%; }

CUSTOMIZE
- Update text in index.html.
- Change colours near the top of style.css in the :root section.
- Project cards can be added in the Projects section when you have real projects to show.

NOTE
The skill progress bars are illustrative placeholders. Adjust or remove them to reflect your actual confidence. The website does not claim completed projects or professional experience.
