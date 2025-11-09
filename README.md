# Multi-Ticket-System
The Multi-Ticket System is a powerful Discord bot extension that provides a complete solution for managing support tickets, user inquiries, and feedback. It offers customizable ticket categories, advanced configuration options, and robust moderation tools.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# 🎫 Multi-Ticket System
### 📝 What this system is capable of

This bot extension made by TheHolyOneZ is designed to be a **complete support solution** for Discord communities, businesses, and moderation teams.  
Instead of managing requests manually, the bot provides an **organized ticketing system** where members can open private help channels with just one click.

- **Multiple Ticket Categories** – You can create different categories (e.g., "General Support", "Billing Help", "Appeals") so each type of request is handled in the right place. Each category can have its own welcome message, form fields, and roles assigned.  
- **Fully Customizable Panels** – You decide how the ticket panels look: titles, descriptions, button names, emojis, and even images. You can have a global panel for all support, or separate panels per category.  
- **Automated Management** – Tickets won’t pile up or get forgotten. Inactive tickets can auto-close after a set time, and if staff don’t respond in time, the system can tag the ticket and notify escalation roles (SLA).  
- **Logging & Transparency** – Every action (ticket creation, closing, admin changes) can be logged in channels you choose, so staff always have a clear record of what’s happening.  
- **Transcripts** – When a ticket closes, a transcript can automatically be saved and sent to a channel in text or HTML format. Perfect for record-keeping or dispute resolution.  
- **Rating & Feedback** – After closing, the bot can ask the user to rate the ticket and optionally leave a comment. This helps track how well support is performing.  
- **Role-Based Permissions** – Only the roles you allow can see, manage, or claim tickets. You can also block certain users entirely from opening tickets.  
- **Data & Backups** – Server owners can view statistics, export them as CSV or JSON, reset counters, or even back up and restore the full configuration in case of mistakes.  

In short, this bot extension is more than just a ticket opener: it’s a **complete help desk system inside Discord**. It brings together automation, tracking, customization, and reporting — without needing any coding or external tools.  

---
[p] = Your prefix eg. "!"

Command: [p]ticketpanel
---

## ✨ Features

- 🎟️ Multiple ticket categories with custom buttons, colors, and fields
- 🎨 Customizable panels (per-category or global)
- 🔒 Role-based permissions (support, admin, required roles, blacklist)
- 📜 Automatic transcript saving in **TXT/HTML**
- ⭐ Ticket rating system with feedback messages
- 🤖 Automation (auto-close inactive tickets, SLA escalation, warnings)
- 🔔 Logging for creation, closing, and audit tracking
- 🏷️ Custom tags (`resolved`, `pending`, `important`, etc.)
- 💾 Export and backup ticket data (CSV, JSON)
- 🧹 Reset statistics and ticket counter

---

## 🖱️ Control Panel Overview

All configuration happens inside Discord via a **control panel**.  
You navigate using **buttons** and make changes using **dropdown menus** or **modals** (pop-up forms).

### 🔑 Navigation Buttons

- **🏠 Main** – Overview with quick actions  
- **⚙️ General** – Ticket naming, welcome messages, and toggles  
- **🔒 Permissions** – Manage channels, roles, and blacklist  
- **🗂️ Categories** – Add/edit/remove ticket categories  
- **🎨 Panel** – Customize panels and button styles  
- **🏷️ Tags** – Add/remove tags for tickets  
- **🔔 Notifications** – Configure logging channels  
- **📜 Transcripts** – Setup transcript saving  
- **🤖 Automation** – Auto-close & SLA settings  
- **⭐ Ratings** – Rating system setup  
- **💾 Data** – Export, backup, restore, and reset stats  

---

## 📋 Dropdown Menus & Buttons

Below is a **complete list** of what each button/dropdown lets you do.

---

### 🏠 Main (Quick Actions)
- 🚀 **Deploy Global Ticket Panel** – Send the main ticket panel message to your chosen channel.  
- 🎟️ **View Active Tickets** – See a paginated list of currently open tickets.  
- 🛑 **Force-Close All Tickets** – Close every open ticket at once (with confirmation).  

---

### ⚙️ General Settings
- 🔧 **Edit General Settings** – Set:
  - Ticket naming format (e.g. `ticket-{number}-{user}`)
  - Max open tickets per user
  - Default welcome message inside new tickets  
- 👋 **Claim System** – ON/OFF toggle (staff can "claim" tickets).  
- ⭐ **Rating System** – ON/OFF toggle.  
- ✅ **Confirmation on Close** – Require a confirm before closing.  
- ✍️ **Reason on Close** – Ask staff for a reason when closing.  
- 📨 **DM on Close** – DM the ticket creator when their ticket closes.  
- 🔔 **Ping Support on Open** – Ping support roles when a ticket is created.  

---

### 🔒 Permissions & Channels
- 📢 **Set Panel Channel** – Choose where the ticket panel is posted.  
- 📂 **Set Ticket Category** – Choose the Discord category where new ticket channels are created.  
- 🛠️ **Manage Support Roles** – Add/remove roles that can respond to tickets.  
- 👑 **Manage Admin Roles** – Add/remove admin roles with full control.  
- 🚫 **Manage Blacklisted Users** – Block certain users from opening tickets.  

---

### 🗂️ Categories
- ➕ **Add New Category** – Create a category with:
  - Name, description, emoji, color
  - Priority level (affects SLA handling)
- ✏️ **Edit a Category** – Change category details.  
- ➖ **Remove a Category** – Delete a category.  
- 📝 **Manage Custom Fields** – Add form fields shown to users when opening tickets (e.g. "Username", "Order ID").  
- 👥 **Manage Category Roles** – Add support/required roles per category.  

---

### 🎨 Panel Customization
- 🌍 **Edit Global Panel Content** – Change global panel title & description.  
- 🗂️ **Manage Category Panels** – Customize text, button label, emoji, and image per category.  
- 📌 **Deploy Category Panel** – Post a category-specific ticket panel.  
- ✨ **Set Global Button Style** – Choose button color (Primary, Secondary, Success, Danger).  
- 👆 **Switch Interaction Style** – Change between **buttons** and **dropdown menus**.  

---

### 🏷️ Tags
- ➕ **Add a Tag** – Create new tags like `urgent`, `solved`.  
- ➖ **Remove a Tag** – Delete an existing tag.  

---

### 🔔 Notifications
- 📥 **Set Ticket Creation Log** – Where to log when tickets open.  
- 📤 **Set Ticket Close Log** – Where to log when tickets close.  
- 🛡️ **Set Audit Log Channel** – Full log of all config/admin actions.  

---

### 📜 Transcripts
- 📜 **Set Transcript Channel** – Where saved transcripts are sent.  
- 🕒 **Set Timezone** – Choose the timezone for transcript timestamps.  
- 📄 **Set Format** – Save as `.txt` or `.html`.  

---

### 🤖 Automation
- ⚙️ **Edit Automation Settings** – Configure:
  - Auto-close inactive tickets after X hours
  - Send warning before auto-close
  - SLA (response time limit in hours)
  - SLA breach tag
  - SLA escalation message
- 📢 **Set SLA Escalation Channel** – Where SLA breach alerts are sent.  
- 👑 **Manage SLA Escalation Roles** – Roles to ping when SLA is breached.  

---

### ⭐ Ratings
- 📢 **Set Rating Channel** – Where ratings are posted.  
- ✍️ **Edit Rating Messages** – Customize rating embed title, description, and thank-you message.  
- 💬 **Prompt for Comment** – Toggle whether users can leave a written comment when rating.  

---

### 💾 Data Management
- 🧹 **Reset All Statistics** – Clear ticket stats and reset ticket counter.  
- 📄 **Export Data as CSV** – Download ticket stats/data in CSV format.  
- 💾 **Export Data as JSON** – Download in JSON format.  
- 📦 **Create Backup** – Download your full configuration.  
- 📤 **Restore from Backup** – Upload a saved config to restore.  

---

