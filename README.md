# Discord RP Factory Bonus Verification Bot

A Discord bot built with **Discord.js v14** and **SQLite** (`sql.js`) designed to fully automate RP Factory attendance verification, live progress tracking, bonus payment list generation, and RP ticket notification.

---

## Features & Highlights

* 📷 **Attendance Proof Submission**: Interactive Discord Modal for entering RP Name & RP ID followed by a 2-minute screenshot uploader.
* 🛡️ **Head Coordinator Review**: Private staff review channel with interactive cards (`✅ Approve`, `⭐ Approve as Sub`, `❌ Reject`).
* 📊 **Live Progress Dashboard**: Real-time updating stats embed in staff review channel.
* 📜 **Automatic Bonus List**: Automatically formats and posts the profit payment list in the Bonus List channel as soon as **25 main players** are approved.
* 📮 **RP Ticket Manager Notification**: Dedicated button to ping all approved main roster & substitute players once RP tickets are issued.
* 🔒 **Anti-Abuse Protections**: Enforces single submission per Discord user & unique RP ID per event, stores review timestamps and staff IDs in SQLite audit logs.

---

## Installation & Setup

### Prerequisites
* Node.js (v18 or higher)
* A Discord Bot created on the [Discord Developer Portal](https://discord.com/developers/applications)

### Step 1: Clone & Install Dependencies
```bash
git clone <repository-url>
cd RP-TICKET
npm install
```

### Step 2: Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Fill in your bot credentials in `.env`:
```env
DISCORD_TOKEN=your_bot_token_here
CLIENT_ID=your_client_id_here
GUILD_ID=your_guild_id_here  # Optional: For instant guild slash command deployment
```

> ⚠️ **Important**: Ensure your Discord Bot has **Message Content Intent** enabled under the **Bot** tab in the Discord Developer Portal.

---

## Deploying Slash Commands

Run the command deployer script:
```bash
npm run deploy
```

---

## Running the Bot

Start the bot:
```bash
npm start
```

---

## Server Configuration (`/setup`)

A server Administrator or Head Coordinator must run the `/setup` slash command to map channels and roles:

```
/setup
  proof_channel:        # Channel where players click 'Submit Proof'
  staff_channel:        # Private channel for staff to review submissions
  bonus_channel:        # Channel where profit bonus list is posted
  notify_channel:       # Channel where players are pinged when tickets are sent
  hc_role:              # Head Coordinator role (can approve/reject proofs)
  ticket_manager_role:  # RP Ticket Manager role (can click 'RP Tickets Sent')
```

You can view current server configuration anytime using `/config`.

---

## Workflow & Slash Commands

### 1. Start Event (`/startevent`)
Head Coordinator runs:
```
/startevent title:"RP Factory 21-07-2026"
```
* Posts the **Attendance Verification Embed** in the Proof Channel.
* Initializes the **Live Event Dashboard** in the Staff Review Channel.

### 2. Player Proof Submission
1. Player clicks **📷 Submit Proof** button.
2. Modal pops up requesting **RP Name** and **RP ID**.
3. Bot prompts user to upload a screenshot within **2 minutes**.
4. Upon upload, submission card is dispatched to the Staff Review Channel.

### 3. Staff Review & Approval
Head Coordinators review each submission with action buttons:
* **`✅ Approve`**: Marks player as approved (counts towards 1-25 main roster list).
* **`⭐ Approve as Sub`**: Marks player as approved substitute (placed in 26+ section).
* **`❌ Reject`**: Rejects submission.

### 4. Live Dashboard & Automatic Bonus List
* The Live Dashboard updates in real time.
* When **all 25 main players** are approved, the bot automatically posts the formatted bonus list in the Bonus List Channel with the **`📮 RP Tickets Sent`** button.

### 5. Ticket Notification
* A member with the **RP Ticket Manager** role clicks **`📮 RP Tickets Sent`**.
* The bot pings all approved players in the Notification Channel:
  ```
  @Player1 @Player2 @Player3 ... @Sub1 @Sub2

  ✅ RP tickets have been successfully sent to your postal.

  Thank you for participating in today's RP Factory event.
  ```
* Disables the button and marks the event as completed.

---

## Additional Staff Commands

* `/resetsubmission [player] [rpid]`: Resets a player's submission for the active event so they can re-upload proof.
* `/closeevent [generate_bonus_list]`: Manually completes or closes the active event.
* `/config`: Displays configured channels and roles.

---

## Database & Persistence
The bot uses SQLite (`sql.js`) to persist all data locally in `bot_data.db`:
* Server configuration (`guild_config`)
* Events (`events`)
* Player Submissions (`submissions`)
* Staff Audit Logs (`audit_logs`)
