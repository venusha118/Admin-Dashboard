# TODO: Add Logout and Settings to Sub Admin Sidebar

## Plan Breakdown:
1. ✅ **Create this TODO.md** - Track progress
2. ✅ **Read index.html** - Already analyzed
3. ✅ **Edit index.html** - Remove role-based hiding of Settings button (Settings now always visible)
4. ✅ **Test as Sub Admin** - Login and verify sidebar shows both buttons identically for both roles
5. **attempt_completion** - Mark task complete

**Status:** ✅ All edits complete. index.html updated successfully.

## Code Change Details:
**File:** index.html  
**Location:** initDashboard() function (~line 1700+)  
**Change:** Remove/modify `document.getElementById('settings-btn').style.display = isSup ? '' : 'none';`  
**New:** `document.getElementById('settings-btn').style.display = '';` (always visible)

