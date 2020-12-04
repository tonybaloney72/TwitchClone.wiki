# Frontend Routes
* `/`
  - `Splash`
* `/login`
  - `SessionForm`
* `/signup`
  - `SessionForm`
* `/:username` - this may be channelname? ex: www.twitch.tv/savjz
  - `LiveChat`
  - `LiveStream`
* `/:username/clips` - may rename this 'videos' later?
  - `Clips`
    - `ClipItems`
* `/:username/clips/:clipname`
  - `ClipItem`
* `/settings`
  - `DashboardProfile`