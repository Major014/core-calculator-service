# 🎫 Bug Ticket: BUG-404-CALC

| Field | Detail |
| :--- | :--- |
| **Ticket ID** | BUG-404-CALC |
| **Priority** | 🔴 High |
| **Reporter** | Quality Assurance (QA) Team |
| **Component** | Front-end UI / Assets |
| **Status** | Open |
| **Assignee** | Junior Software Engineer (Student) |

---

## 📝 Problem Summary
The design team has finished styling the new **CosmoCalc** app. However, during staging verification, QA discovered that the calculator is completely unresponsive. Clicking buttons or typing does not update the screen. The bottom status bar shows:
`Script Status: Offline (JavaScript 404)`

Checking the browser Console (F12 / Inspect Element), we see the following error:
`GET http://.../js/script.js net::ERR_ABORTED 404 (Not Found)`

It appears the developer who created the calculator engine (Sarah) went home sick and might have misplaced the JavaScript file in the wrong directory or reference path before pushing.

---

## 📋 Steps to Reproduce
1. Open the calculator `index.html` in your web browser.
2. Try clicking on any number button or the clear button.
3. Observe that nothing happens (no output is displayed).
4. Look at the status bar at the bottom: it remains red/offline.
5. Right-click the page, select **Inspect**, and go to the **Console** tab. You will see a `404 Not Found` error for `js/script.js`.

---

## 🛠️ Your Assignment (How to Fix)

As the developer covering for Sarah, you need to fix this bug using your command-line (bash) and Git skills:

1. **Investigate the Repository Structure:**
   Open your terminal and look at the project folders. Find where the JavaScript file actually is.
   *Hint: Use commands like `ls` or `find .` to list the files.*

2. **Move the File to the Correct Directory:**
   The HTML is looking for the script at `js/script.js`. If the `js` folder does not exist, you must create it, and then move the JavaScript file to its proper place.
   *Commands to use:*
   - `mkdir` to create directories.
   - `mv` to move the file.

3. **Verify the Fix:**
   Refresh the page in your browser. 
   - The status bar at the bottom should now turn **green** and say **`Script Status: Online (Ready)`**.
   - Clicking buttons and using your keyboard keys should now perform calculations successfully.
   - Verify that there are no red 404 errors left in the DevTools console.

4. **Submit Your Code:**
   Once verified:
   - Create a new Git branch: `git checkout -b fix/bug-404-calc`
   - Stage the changes: `git add .` (Make sure to remove the old empty folders if any remain).
   - Commit the changes: `git commit -m "fix: move script.js to correct js/ folder directory"`
   - Push to your fork and open a **Pull Request (PR)** against the main repository.

---

*Thank you for your help! Feel free to ask your team lead (instructor) if you run into any questions.*
