# OnTrack — User Guide

OnTrack helps you build habits, organize daily responsibilities, monitor progress, and celebrate personal milestones.

If the application is not running yet, follow the [Setup Guide](README.md). Open <http://localhost:5173> to begin.

## 1. Create an account and log in

1. Select the sign-up option on the home page.
2. Enter your first name, last name, email address, password, and password confirmation.
3. Submit the form and log in with your email and password if needed.
4. From the home page, open your dashboard.

Your habits and progress are associated with your account.

## 2. Dashboard

The dashboard is the main page for managing your daily routine. It displays today's habit check-ins, points, streaks, achievements, daily tracking, tasks, goals, and events. Use the navigation links to move between these sections or open the dedicated management pages.

## 3. Track daily habits

1. Scroll to **Daily habit tracking**.
2. Choose the date you want to log.
3. Enter your water intake in cups, sleep in hours, or values for your custom habits.
4. Click **Save habits**.
5. Review the saved entries, daily progress, and targets.

You can select a previous date to log or update past activity. If a save reports an error, review the values and retry; some earlier entries may already have been saved.

## 4. Manage habits

Open **Manage habits** from the dashboard.

- **Add a custom habit:** Enter a name and measurement unit, such as Reading and minutes, then click **Add habit**.
- **Add habit groups:** Browse categories, select the habits you want from a preset group, and click **Add Group**. Existing duplicates are skipped.
- **Edit:** Change the name or unit of a custom habit and save. Built-in habit names and units are fixed.
- **Schedule:** Select the weekdays on which you plan to perform each habit. Previous schedules are preserved.
- **Remove:** Confirm removal to hide a habit from active tracking without deleting its previous entries.
- **Restore:** Find a removed habit and restore it to active tracking.

## 5. Set daily targets

1. Open **Manage habits** and find an active habit.
2. Select **Set target** and enter a positive daily quantity, such as 8 cups of water or 30 minutes of reading.
3. Save the target and return to the dashboard.
4. Log your habit and click **Save habits** to update the **Daily targets** panel.

For example, logging 4 cups against an 8-cup target displays 50%. The progress bar stops at 100%, but the actual saved value remains visible. Use **Edit target** or **Remove target** to change or remove the goal.

Targets are optional and separate from points, streaks, calendar completion, and rewards. Past dates are compared with the current target. Changing a custom habit's unit does not automatically convert old values or targets.

## 6. View habit history and streaks

Open **Habit History** to view the monthly calendar. Navigate between months, filter by habit, and select a date to see completed and incomplete scheduled habits and the daily completion percentage.

The dashboard's **Habit streaks** section shows current and longest streaks. Positive check-ins on scheduled days count toward a streak; unscheduled days do not break it. An unlogged scheduled day today is pending until the day ends.

## 7. Manage tasks, goals, and events

Use the corresponding dashboard section to organize your responsibilities.

| Feature | How to use it |
| --- | --- |
| Tasks | Enter a task and its scheduling information as applicable, add it, and mark it complete when finished. |
| Goals | Add a goal, track it in the list, and mark it complete when achieved. |
| Events | Add an event with its date, time if applicable, and optional location. |

Use the delete controls to remove items you no longer need.

## 8. Points and achievements

The dashboard displays points earned through qualifying activities and achievements unlocked by reaching milestones. Check the **Achievements** section to view progress. Daily quantity targets do not award extra points by themselves.

## 9. Create and claim rewards

Open **Rewards** from the dashboard.

1. Under **Plan your reward**, enter a title and optional description.
2. Choose the activity or milestone required to unlock it.
3. Select the linked item if required and add an optional photo (JPEG, PNG, or WebP, up to 2 MB).
4. Click **Save my reward**.
5. Complete the requirement and return to the Rewards page. Use **Refresh progress** if needed.
6. When the reward is ready, optionally enter a celebration note and click **Claim my reward**.

| Reward type | Unlock requirement |
| --- | --- |
| Task | Complete the linked task. |
| Goal | Complete the linked goal. |
| Event | Reach the scheduled event start date/time. |
| Habit milestone | Log a positive value for the selected active habit on the required number of distinct days (1–365). |
| Daily | Log positive activity in any active habit today. |
| Seven-day | Log positive activity in any active habit on each of seven consecutive days, including today. |

Task, goal, event, and habit milestone rewards can be claimed once per reward. Daily rewards can be claimed once per calendar day; seven-day rewards can be claimed once per non-overlapping seven-day window. Future entries and inactive habits do not count. An event reward becoming available does not confirm attendance.

View previous claims in **Celebration history**. Rewards are personal treats you plan for yourself; OnTrack does not provide money, gifts, or purchases.

## 10. Notifications

Click the notification bell on the dashboard to review reminders for upcoming or overdue tasks and unfinished daily habits. Open a notification to visit its related section, mark individual notifications as read, or select **Mark all read**.

Notifications are generated when the authenticated dashboard requests them; they are not a separate email or push notification service.

## 11. Profile and logout

Open your profile to update your name, biography, or profile picture. Save your changes before leaving the page. When finished, use the logout control to end your session.

## Quick reference

| Page | Local path |
| --- | --- |
| Home | `/` |
| Sign up | `/signup` |
| Log in | `/login` |
| Dashboard | `/dashboard` |
| Manage habits | `/habits/manage` |
| Habit history | `/habits/history` |
| Rewards | `/rewards` |
| Profile | `/profile` |

If your progress does not load or save, confirm both application servers are running and refer to the [Setup Guide](README.md) for troubleshooting.
