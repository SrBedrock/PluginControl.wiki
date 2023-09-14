### Configuration
| Option         | Description                                                                    |
|----------------|--------------------------------------------------------------------------------|
| `enabled`      | Whether the plugin is enabled or not.                                          |
| `action`       | [Action to take if all listed plugins are not enabled.](#actions)              |
| `kick-message` | Message sent to the player when the `disallow-player-login` action is enabled. | 
| `plugins`      | List of plugins to be enabled when the server starts.                          |
| `groups`       | List of groups to be enabled when the server starts.                           |

### Actions

| Action Type             | Description                                                                           |
|-------------------------|---------------------------------------------------------------------------------------|
| `log-to-console`        | Sends a warning (`log-to-console` inside lang.yaml) in the console.                   |
| `disallow-player-login` | Block player from enter the server with a message (`kick-message` inside config.yml). |
| `shutdown-server`       | Shutdown the server with a warning (`disabling-server` inside lang.yml).              |

### Kick Message

Allows you to customize the message sent to the player when the `disallow-player-login` action is enabled.

Can be customized using only [MiniMessage format](https://docs.advntr.dev/minimessage/format.html)