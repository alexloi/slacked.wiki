*Signup flow*
* `/auth/slack` Fires request to Slack
* `/auth/slack/callback`
  1. Slack comes back with an authed user, check if user exists else create 
  2. Check if team exists else create
  3. Get all channels from team, check which channels have been onboarded    
* `/onboard/`
  1. Show channels and ask if they should be imported
  2. If all channels already done, move into dashboard
* `/lounge/` Where the love happens

*Resources*
- Team:
  - List channels: https://slack.com/api/channels.list?token=token
  - List users: https://slack.com/api/users.list?token=token