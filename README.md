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
# Multi-Ticket System

A comprehensive, feature-rich ticket management system for Discord servers.

## Overview

The Multi-Ticket System is a powerful Discord bot extension that provides a complete solution for managing support tickets, user inquiries, and feedback. It offers customizable ticket categories, advanced configuration options, and robust moderation tools.

## Features

### Core Functionality
- **Multiple Ticket Categories**: Create custom categories for different types of support (bug reports, user reports, role requests, etc.)
- **Customizable Ticket Panels**: Design attractive ticket panels with custom colors, descriptions, and buttons
- **Ticket Transcripts**: Generate and save conversation transcripts in multiple formats (text, HTML, CSV)
- **Staff Management**: Assign specific roles for ticket support and administration
- **Ticket Claiming**: Allow staff to claim tickets to prevent duplicate responses

### Advanced Features
- **Anonymous Tickets**: Option for users to create tickets anonymously
- **Custom Fields**: Add category-specific fields to gather relevant information
- **Tag System**: Organize tickets with customizable tags
- **Auto-Close**: Automatically close inactive tickets after a configurable period
- **Feedback System**: Collect ratings and survey responses after ticket resolution
- **Blacklist System**: Prevent specific users from creating tickets
- **Statistics Tracking**: Monitor ticket volume, response times, and satisfaction ratings
- **Search transcripts per tag**

## Setup Guide

### Basic Setup

1. **Initial Configuration**:
   ```
   !mticket setup
   ```
   This interactive wizard will guide you through the basic configuration.

2. **Create a Ticket Panel**:
   ```
   !mticket panel
   ```
   This will create a panel in your configured channel where users can open tickets.

### Advanced Configuration

- **Custom Categorys**

#### Ticket Categories

Manage ticket categories with:
```
!mticket category
!mticket category add
!mticket category edit <index>
!mticket category remove <index>
```

#### Support Roles

Configure which roles can access tickets:
```
!mticket roles
```

#### System Settings

Adjust various system settings:
```
!mticket settings
```

Settings include:
- Ticket cooldown
- Maximum open tickets per user
- Auto-close duration
- Anonymous ticket options
- Transcript format
- And many more

#### Feedback System

Configure the rating and survey system:
```
!mticket survey
```

#### Statistics

View ticket usage statistics:
```
!mticket stats
```

#### User Management

Manage blacklisted users:
```
!mticket blacklist add @user
!mticket blacklist remove @user
!mticket blacklist clear
```

#### Tag Management

Customize available ticket tags:
```
!mticket tags add <tag>
!mticket tags remove <tag>
!mticket tags emoji <tag> <emoji>
!mticket search <tag> 
```

#### Data Export

Export ticket data for analysis:
```
!mticket export csv
!mticket export json
```

## Ticket Workflow

1. **Creation**: User selects a category from the ticket panel
2. **Information Collection**: User fills out category-specific fields
3. **Staff Response**: Support team members can claim and respond to tickets
4. **Resolution**: Tickets can be closed by staff or the creator (if allowed)
5. **Feedback**: Users can rate their experience and complete a survey
6. **Archiving**: Transcripts are saved for future reference

## Customization Options

- **Panel Styles**: Choose from modern, classic, minimal, or custom styles
- **Color Schemes**: Set custom colors for various elements
- **Custom Messages**: Personalize welcome messages, closing messages, etc.
- **Ticket Naming**: Configure how ticket channels are named
- **Button Appearance**: Customize the look of ticket buttons

## Best Practices

- Create specific categories for common request types
- Add custom fields to gather relevant information upfront
- Set reasonable auto-close durations based on your server's activity
- Regularly review ticket statistics to identify improvement areas
- Use tags to organize and prioritize tickets effectively

## Troubleshooting

- **Missing Permissions**: Ensure the bot has proper channel and role management permissions
- **DM Issues**: Rating and survey features require users to have DMs enabled
- **Channel Limits**: Be mindful of Discord's channel limits in your server
- **Transcript Errors**: Make sure the bot has file attachment permissions

## Credits

Developed by TheHolyoneZ

---

For more information or support, contact the bot developer.
