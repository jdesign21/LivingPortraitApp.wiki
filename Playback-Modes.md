# Playback Modes

LivingPortraitApp offers three playback modes that control how videos are selected and played on your portrait display.

## Single

**What it does:** Plays one selected video.

1. Open the **Mode** section in the web interface.
2. Set **Playback Mode** to `Single`.
3. Use **Select Video** to choose the video you want.
4. Click **Save Settings**.

Use Single mode when you want your portrait to display a specific video rather than automatically switching between videos.

## Random

**What it does:** Automatically selects videos from your active video collection.

1. Set **Playback Mode** to `Random`.
2. Set **Change Video Every** to the interval you want.
3. Click **Save Settings**.

The interval can be set from 1 to 60 minutes. Videos marked inactive are excluded from the normal playlist selection.

You can also enable **Trigger Change** to change the selected video when motion triggers playback, instead of using the automatic interval.

## Fixed Order

**What it does:** Plays videos according to a defined playlist order.

1. Set **Playback Mode** to `Fixed Order`.
2. Arrange the videos in the **Fixed Playlist Order** list by dragging and dropping them.
3. Set **Change Video Every** to choose the automatic switching interval, or enable **Trigger Change**.
4. Click **Save Settings**.

Use Fixed Order when you want more control over the sequence of videos.

### Shuffle Playlist

The **Shuffle Playlist** button randomly rearranges the active videos in the playlist. The resulting order is then used by Fixed Order mode.

## Triggered Mode

**What it does:** Changes playback behavior so the application waits for motion detection to trigger playback.

1. Enable **Triggered Mode**.
2. Set **Trigger Delay** if you want to delay playback after motion is detected.
3. Click **Save Settings**.

Trigger Delay is measured in seconds and can be configured from 0 to 600 seconds in 5-second increments.

### Trigger Change

Trigger Change is available in Random and Fixed Order modes. When enabled, a motion trigger can select a different video rather than relying on the automatic switching interval.

When Trigger Change is enabled, the automatic interval is disabled.

## Pause System

The **Pause System** control temporarily stops normal playback. Use it when you need to pause the portrait without changing your playlist configuration.

## Important Notes

- Random and Fixed Order require at least two available videos in the interface.
- Single mode uses the video selected in **Select Video**.
- Trigger Change is not available in Single mode.
- Save your settings after making changes so the application can apply them.