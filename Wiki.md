# Message Variables

## Member Variables

| Variable | Description |
|---|---|
| `{user}` | Mentions the member |
| `{user.mention}` | Mentions the member |
| `{user.name}` | Username |
| `{user.display_name}` | Display name |
| `{user.global_name}` | Global name |
| `{user.id}` | User ID |
| `{user.tag}` | Username and discriminator |
| `{user.avatar}` | Member's avatar URL |
| `{user.default_avatar}` | Default avatar URL |
| `{user.created_at}` | Account creation date |
| `{user.created_at_timestamp}` | Account creation Unix timestamp |
| `{user.is_bot}` | Whether the member is a bot |
| `{user.is_system}` | Whether the member is a system user |
| `{user.nickname}` | Member's nickname |
| `{user.color}` | Member's role color |
| `{user.top_role}` | Member's highest role mention |
| `{user.top_role.name}` | Member's highest role name |
| `{user.top_role.mention}` | Member's highest role mention |
| `{user.joined_at}` | Date the member joined the server |
| `{user.joined_at_timestamp}` | Join date Unix timestamp |
| `{user.boosting}` | Whether the member is boosting |
| `{user.boost_since}` | Date the member started boosting |
| `{user.pending}` | Whether the member is pending verification |
| `{user.roles}` | Member's roles |
| `{user.roles_count}` | Number of member roles |
| `{user.status}` | Member's Discord status |
| `{user.activity}` | Member's current activity |
| `{user.activities}` | Member's activities |
| `{user.is_mobile}` | Whether the member is online on mobile |
| `{user.is_desktop}` | Whether the member is online on desktop |
| `{user.is_web}` | Whether the member is online on web |

## Server Variables

| Variable | Description |
|---|---|
| `{server}` | Server name |
| `{server.name}` | Server name |
| `{server.id}` | Server ID |
| `{server.icon}` | Server icon URL |
| `{server.banner}` | Server banner URL |
| `{server.splash}` | Server splash URL |
| `{server.description}` | Server description |
| `{server.owner}` | Server owner's mention |
| `{server.owner.name}` | Server owner's username |
| `{server.owner.id}` | Server owner's ID |
| `{server.created_at}` | Server creation date |
| `{server.created_at_timestamp}` | Server creation Unix timestamp |
| `{server.member_count}` | Number of members |
| `{server.members_count}` | Number of members |
| `{server.boost_count}` | Number of server boosts |
| `{server.boost_level}` | Server boost level |
| `{server.verification_level}` | Server verification level |
| `{server.explicit_content_filter}` | Server content filter level |
| `{server.features}` | Server features |
| `{server.roles_count}` | Number of server roles |
| `{server.channels_count}` | Number of server channels |
| `{server.text_channels_count}` | Number of text channels |
| `{server.voice_channels_count}` | Number of voice channels |
| `{server.categories_count}` | Number of channel categories |
| `{server.emojis_count}` | Number of custom emojis |
| `{server.stickers_count}` | Number of stickers |

## Channel Variables

| Variable | Description |
|---|---|
| `{channel}` | Mentions the channel |
| `{channel.name}` | Channel name |
| `{channel.id}` | Channel ID |
| `{channel.mention}` | Mentions the channel |
| `{channel.category}` | Channel category name |
| `{channel.category_id}` | Channel category ID |
| `{channel.topic}` | Channel topic |

## Date and Time Variables

| Variable | Description |
|---|---|
| `{date}` | Current date |
| `{time}` | Current time |
| `{datetime}` | Current date and time |
| `{year}` | Current year |
| `{month}` | Current month number |
| `{month_name}` | Current month name |
| `{day}` | Current day |
| `{weekday}` | Current weekday |
| `{hour}` | Current hour |
| `{minute}` | Current minute |
| `{second}` | Current second |
| `{unix_timestamp}` | Current Unix timestamp |
| `{utc_date}` | Current UTC date |
| `{utc_time}` | Current UTC time |

## Bot Variables

| Variable | Description |
|---|---|
| `{bot}` | Mentions the bot |
| `{bot.name}` | Bot username |
| `{bot.id}` | Bot ID |
| `{bot.avatar}` | Bot avatar URL |
| `{bot.created_at}` | Bot account creation date |
| `{bot.latency}` | Bot latency in milliseconds |
| `{bot.guilds_count}` | Number of servers the bot is in |
| `{bot.users_count}` | Number of users the bot can see |

## Extra Variables

| Variable | Description |
|---|---|
| `{member_number}` | Current server member count |
| `{random_number}` | Random number from 1 to 100 |

## JSON Examples

### Basic Welcome Message

```json
{
  "content": "Welcome {user.mention} to {server.name}!"
}
```

### Welcome Message with Member Information

```json
{
  "content": "Welcome {user.mention}! You are member #{member_number}."
}
```

### Embed Welcome Message

```json
{
  "content": null,
  "embeds": [
    {
      "title": "Welcome to {server.name}!",
      "description": "Hey {user.mention}, we're glad you're here.",
      "thumbnail": {
        "url": "{user.avatar}"
      },
      "fields": [
        {
          "name": "Member",
          "value": "{user.display_name}",
          "inline": true
        },
        {
          "name": "Member Number",
          "value": "{member_number}",
          "inline": true
        }
      ],
      "footer": {
        "text": "Member #{member_number} • {date}"
      }
    }
  ]
}
```

### Server Information Embed

```json
{
  "content": null,
  "embeds": [
    {
      "title": "Welcome to {server.name}",
      "description": "You're joining a community of {server.member_count} members.",
      "thumbnail": {
        "url": "{server.icon}"
      },
      "fields": [
        {
          "name": "Server Owner",
          "value": "{server.owner}",
          "inline": true
        },
        {
          "name": "Server Created",
          "value": "{server.created_at}",
          "inline": true
        },
        {
          "name": "Boost Level",
          "value": "{server.boost_level}",
          "inline": true
        }
      ]
    }
  ]
}
```

### Roles and Activity Embed

```json
{
  "content": null,
  "embeds": [
    {
      "title": "Welcome {user.name}!",
      "description": "Welcome to {server.name}, {user.mention}.",
      "fields": [
        {
          "name": "Your Roles",
          "value": "{user.roles}",
          "inline": false
        },
        {
          "name": "Your Activity",
          "value": "{user.activity}",
          "inline": true
        },
        {
          "name": "Account Created",
          "value": "{user.created_at}",
          "inline": true
        }
      ],
      "footer": {
        "text": "Joined at {time}"
      }
    }
  ]
}
```

## Example Preview

**Message:**

```text
Welcome {user.mention} to {server.name}!
You're member #{member_number}.
```

**Preview:**

```text
Welcome @Suraj to My Server!
You're member #42.
```

Some values may show `Not set`, `No roles`, or similar fallback text when Discord does not provide that information.