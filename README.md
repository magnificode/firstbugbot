# FirstBugBot

FirstBugBot is a Twitter bot that finds open GitHub issues labeled **"Good First Bug"** and tweets them to help developers discover beginner-friendly open-source contribution opportunities.

## Features

- Searches GitHub for open issues labeled `good first issue`.
- Avoids tweeting the same issue more than once.
- Uses different tweet messages to keep posts varied.
- Queues tweets and spaces them 15 minutes apart.
- Checks for new issues every 24 hours.
- Uses Firebase to keep track of previously tweeted issues.

## Requirements

- Node.js
- npm
- Firebase project
- Twitter developer credentials

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/firstbugbot.git
cd firstbugbot