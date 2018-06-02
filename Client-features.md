
With the CheatBreaker API, you can display Notifications, Waypoints, Cooldown Timers, and more to players who are running the CheatBreaker client.

## Holograms
The CheatBreaker client allows the server to send holograms. Holograms get cleared whenever the client switches server or world.

### Sending Holograms
To send a client a hologram you use `CheatBreakerAPI.getInstance().addHologram(Player player, UUID id, Vector position, String[] lines)`

### Updating a hologram
To update an existing hologram you use `CheatBreakerAPI.getInstance().updateHologram(Player player, UUID id, String[] lines)`

### Removing a hologram
To remove an existing hologram you use `CheatBreakerAPI.getInstance().removeHologram(Player player, UUID id)`

## Waypoints

### Sending Waypoints
To send a client a server waypoint you use `CheatBreakerAPI.getInstance().sendWaypoint(Player player, CBWaypoint waypoint)`

### Removing Waypoints
To remove a waypoint on the client use `CheatBreakerAPI.getInstance().removeWaypoint(Player player, CBWaypoint waypoint)`

## Cooldowns

### Sending Cooldowns
To send a client a cooldown you use `CheatBreakerAPI.getInstance().sendCooldown(Player player, CBCooldown cooldown)`

### Clearing Cooldowns
To clear a cooldown use `CheatBreakerAPI.getInstance().clearCooldown(Player player, CBCooldown cooldown)`

## Titles and Subtitles
Like in newer versions you can send titles and subtitles to users running the CheatBreaker client. Titles appear on the center of a users screen with subtitles below them.

To send a client a title or subtitle you use
 `CheatBreakerAPI.getInstance().sendTitle(Player player, TitleType type, String message, Duration displayTime)`
