# Submitting Inquiries via the Website

This feature allows you to send game logs and other data from Among Us to the website in order to **report bugs** or **ask the administrators questions or make suggestions**. There is no need to open Discord and issue a ticket.

When you select a report type from the in-game menu, the support page opens in your browser. You do not need to type your message within the game; enter the content into the form on the support page and submit it there. If you select "Bug Report," the game logs used to identify the cause will be attached automatically.

- This form is for submitting reports only. **We do not provide individual replies.** If you require a reply, please submit a ticket via the Discord server.
- To prevent a large number of reports from being sent in a short period of time, **you can submit up to 2 reports per 30 minutes**.
- We do not guarantee an individual response to every report, question, or suggestion.
- We may not respond to submissions deemed to contain inappropriate content, spam, or malicious intent.
- Suggestions are not guaranteed to be implemented or incorporated into the game.

---

## About the Data We Collect

When you submit a report, we collect and store the following data.

### Report Content

We store the title and details entered in the form, the selected report type, the affected version, and the date and time of submission.

### Friend Code

If you submit a report from within the game, your Among Us friend code will be sent along with it. This is intended to facilitate action in cases where inappropriate reports or malicious behavior are confirmed.

Friend codes are **information linked to your Among Us account** and are **not hashed**; they are stored in the database in their original form. Of all the information collected through the reporting feature, this is the data most likely to be traceable to an individual.

If you submit a report directly via the form on the support page, your friend code will not be sent. If you do not want to send your friend code, please submit your report via the support page rather than from within the game.

### Game Logs

When reporting a bug, the game log file (`LogOutput.log`) is automatically attached to help identify the cause.

You can also select and submit multiple log files via the form on the support page. In that case, the total size must not exceed 3 MB.

The logs may contain information such as the following:

- Player names, as well as the names and friend codes of participants who were in the same lobby
- Match records, such as the room code, game settings, and role assignments
- Information about installed Mods and details of any errors that occurred
- File paths (depending on your environment, these may include your computer's username)

If you do not wish to submit logs, please submit your report via the report form on the support page rather than through the game itself. Attaching logs is optional when using the form.

### System Information

To help narrow down the environment where the issue occurred, the following information is sent along with the report. This information does not identify you personally.

- TownOfHost-Fun version
- Among Us game version
- Platform (Steam, Epic Games, etc.)

### ID for Distinguishing Senders

To enforce a limit of 2 reports per 30 minutes, a single ID to distinguish senders is generated and stored in both your browser and the game.

- It is a random string of characters and is not linked to your name, email address, Discord account, or any other personal information.
- Only this ID, the time of the last submission, and the number of submissions within that window are stored in the database.
- It is not used for any purpose other than enforcing the submission limit.
- If you report an issue from within the game, your friend code—rather than this ID—is used as the basis for the limit.

### Information We Do Not Collect

The reporting feature does not collect or store IP addresses, Discord accounts, email addresses, or any Among Us account information other than friend codes.

---

## Data Management

### Retention Period and Deletion

As a general rule, collected data is not automatically deleted.

From a personal information protection standpoint, **if you wish to have your data deleted**, please contact the administrator via Discord. If you reported the issue from within the game, please provide the **friend code** used at the time of submission, and we will delete the corresponding data from the database.

### Storage Location

Collected data is managed using an external database service (Google Cloud Firestore). Access restrictions are in place, and no one other than administrators can view the contents of the database.

Stored data is used solely for responding to reports and for the purpose of preventing abuse and spam. It will not be disclosed or shared with third parties.

### Other Reporting Methods

In addition to the in-game reporting feature, we continue to accept bug reports and inquiries via our Discord server. Please use that channel if you require a reply.

> Our data handling policy and the types of information we collect are subject to change without notice.

---

## Consent to Use

By using this feature to submit reports, questions, or suggestions, you **are deemed to have agreed to the data handling policy and operational rules** outlined on this page.

Depending on the content, we may not respond individually to every report, question, or suggestion. Additionally, submissions deemed inappropriate, spam, or malicious may be ignored or restricted at the administrator's discretion.

We do not guarantee that suggestions will necessarily be implemented or incorporated.

---

Last Updated: September 22, 2026
