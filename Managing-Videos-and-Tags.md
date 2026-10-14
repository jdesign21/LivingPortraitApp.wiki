<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Managing Videos and Tags</span></h1><p><span>The </span><strong><span>Manage Videos</span></strong><span> section lets you upload videos, control which videos are available for playback, organize videos for scheduled playback, and match videos between Primary and Secondary Raspberry Pi devices.</span></p><p><span>To access these features, open the LivingPortraitApp web interface and select </span><strong><span>Manage Videos</span></strong><span>.</span></p><p><span>The section contains three main areas: Videos, Schedule Tags, and Sync Tags, along with an Upload tab.</span></p><h2><span>1. Managing Videos</span></h2><p><span>Open the </span><strong><span>Videos</span></strong><span> tab to view and configure your existing videos.</span></p><h3><span>Enable or Disable a Video</span></h3><p><span>Each video has an enable/disable control.</span></p><ul><li><p><strong><span>Enabled:</span></strong><span> The video is available for normal playlist selection, subject to the selected playback mode, schedule, and other applicable settings.</span></p></li><li><p><strong><span>Disabled:</span></strong><span> The video is excluded from normal active-video selection.</span></p></li></ul><p><span>Disabling a video is useful when you want to keep a video on the Raspberry Pi but temporarily remove it from playback.</span></p><h3><span>Assign Schedule Tags</span></h3><p><span>Schedule Tags organize videos into categories for scheduled playback.</span></p><p><span>A video can have multiple Schedule Tags. For example, you could assign a video to both </span><code><span>Halloween</span></code><span> and </span><code><span>Night</span></code><span>.</span></p><p><span>See the </span><a href="https://chatgpt.com/c/6acfae3b-dd40-83e8-9d82-ae62e80295ae#2-schedule-tags"><span>Schedule Tags</span></a><span> section below for details.</span></p><h3><span>Assign a Sync Tag</span></h3><p><span>Sync Tags associate corresponding videos between a Primary Pi and a Secondary Pi.</span></p><p><span>For example, you could assign the Sync Tag </span><code><span>Portrait01</span></code><span> to the matching video on both devices.</span></p><p><span>See the </span><a href="https://chatgpt.com/c/6acfae3b-dd40-83e8-9d82-ae62e80295ae#3-sync-tags"><span>Sync Tags</span></a><span> section below for details.</span></p><h3><span>Mute Audio</span></h3><p><span>The </span><strong><span>Mute Audio</span></strong><span> option controls whether an individual video plays without its audio.</span></p><p><span>Enable Mute for videos that should play silently while allowing other videos to retain their audio.</span></p><p><span>This setting is useful when some videos contain sound effects or dialogue and others should remain silent.</span></p><h3><span>Delete a Video</span></h3><p><span>Use the </span><strong><span>Delete</span></strong><span> button next to a video to remove it.</span></p><p><strong><span>Important:</span></strong><span> Deleting a video is different from disabling it. Deletion removes the video file from the application.</span></p><p><span>The application requires at least one active video to remain. If deleting a video would leave only one active video, the application switches to Single mode and selects the remaining video.</span></p><p><span>Make sure you no longer need a video before deleting it.</span></p><h3><span>Save Videos</span></h3><p><span>After changing video settings, use </span><strong><span>Save Videos</span></strong><span> to save your changes.</span></p><h2><span>2. Schedule Tags</span></h2><p><span>Schedule Tags categorize videos so that schedules and playback modes can determine which videos are available for playback.</span></p><h3><span>Create a Schedule Tag</span></h3><ol start="1"><li><p><span>Open </span><strong><span>Manage Videos</span></strong><span>.</span></p></li><li><p><span>Select the </span><strong><span>Schedule Tags</span></strong><span> tab.</span></p></li><li><p><span>Enter a name in the Add Schedule Tag field.</span></p></li><li><p><span>Click </span><strong><span>Add Schedule Tag</span></strong><span>.</span></p></li></ol><p><span>Choose a name that describes the category of videos you want to group together.</span></p><p><span>Examples include:</span></p><ul><li><p><code><span>Halloween</span></code></p></li><li><p><code><span>Christmas</span></code></p></li><li><p><code><span>Night</span></code></p></li><li><p><code><span>SpecialEffects</span></code></p></li></ul><p><span>These are example names; you can create categories that suit your setup.</span></p><h3><span>Assign a Schedule Tag to a Video</span></h3><ol start="1"><li><p><span>Open the </span><strong><span>Videos</span></strong><span> tab.</span></p></li><li><p><span>Find the video you want to categorize.</span></p></li><li><p><span>Open its Schedule Tags selector.</span></p></li><li><p><span>Select one or more tags.</span></p></li><li><p><span>Click </span><strong><span>Save Videos</span></strong><span>.</span></p></li></ol><p><span>A video can have multiple Schedule Tags.</span></p><h3><span>Use Schedule Tags with the Schedule</span></h3><p><span>Schedule Tags can be used with your application's scheduling features to determine which videos are eligible for playback during a scheduled time slot.</span></p><p><span>For example, you could organize videos into different categories and configure a schedule to use the appropriate category during a particular period.</span></p><p><span>For instructions on configuring time slots, see the </span><strong><span>Scheduling</span></strong><span> documentation.</span></p><h3><span>Delete a Schedule Tag</span></h3><p><span>Open the </span><strong><span>Schedule Tags</span></strong><span> tab and use the Delete button beside the tag.</span></p><p><span>A Schedule Tag cannot be deleted while it is assigned to videos or referenced by schedules. Remove those assignments and references first.</span></p><h2><span>3. Sync Tags</span></h2><p><span>Sync Tags are used to match corresponding videos between a Primary Raspberry Pi and Secondary Raspberry Pi devices.</span></p><p><span>They are particularly useful when your setup uses multiple portrait displays that need to select matching videos.</span></p><h3><span>How Sync Tags Work</span></h3><p><span>A Sync Tag provides a shared identifier for corresponding videos.</span></p><p><span>For example:</span></p>
Primary Pi | Secondary Pi
-- | --
portrait_a.mp4 — Sync Tag Portrait01 | portrait_left.mp4 — Sync Tag Portrait01
portrait_b.mp4 — Sync Tag Portrait02 | portrait_right.mp4 — Sync Tag Portrait02

<p><span>The filenames do not have to match. The Sync Tags identify the corresponding videos.</span></p><p><span>These are illustrative filenames and tag names.</span></p><h3><span>Create a Sync Tag</span></h3><p><span>Sync Tags must be created on the </span><strong><span>Primary Pi</span></strong><span>.</span></p><ol start="1"><li><p><span>Open </span><strong><span>Manage Videos</span></strong><span> on the Primary Pi.</span></p></li><li><p><span>Select the </span><strong><span>Sync Tags</span></strong><span> tab.</span></p></li><li><p><span>Enter a name in the Add Sync Tag field.</span></p></li><li><p><span>Click </span><strong><span>Add Sync Tag</span></strong><span>.</span></p></li></ol><p><span>Create a separate tag for each group of corresponding videos you want to match.</span></p><h3><span>Assign Sync Tags to Videos</span></h3><ol start="1"><li><p><span>Open the </span><strong><span>Videos</span></strong><span> tab.</span></p></li><li><p><span>Find the video on the Primary Pi.</span></p></li><li><p><span>Assign the appropriate Sync Tag.</span></p></li><li><p><span>Repeat the process for the corresponding video on each Secondary Pi.</span></p></li><li><p><span>Save the video settings on each device.</span></p></li></ol><p><span>Each Sync Tag can be assigned to only one video on each Pi. Do not assign the same Sync Tag to multiple videos on the same device.</span></p><h3><span>Sync Tags to Secondaries</span></h3><p><span>The </span><strong><span>Sync Tags to Secondaries</span></strong><span> button on the Primary Pi sends the Primary's Sync Tag list to registered Secondary devices.</span></p><p><span>Use this when you have created or updated the available Sync Tags and need to distribute the tag list to the Secondary Pis.</span></p><p><span>Distributing the tag list does not replace assigning the appropriate tag to each corresponding video.</span></p><h3><span>Delete a Sync Tag</span></h3><p><span>Use the Delete button beside the tag in the Sync Tags tab.</span></p><p><span>Deleting a Sync Tag also clears that tag from any video assignments that use it. Review those assignments before deleting a tag.</span></p><h2><span>4. Uploading Videos</span></h2><p><span>Use the </span><strong><span>Upload</span></strong><span> tab to add new videos to LivingPortraitApp.</span></p><ol start="1"><li><p><span>Open </span><strong><span>Manage Videos</span></strong><span>.</span></p></li><li><p><span>Select the </span><strong><span>Upload</span></strong><span> tab.</span></p></li><li><p><span>Drag an MP4 video into the upload area or select the file from your device</span></p></li></ol></body></html><!--EndFragment-->
</body>
</html># Managing Videos and Tags

The **Manage Videos** section lets you upload videos, control which videos are available for playback, organize videos for scheduled playback, and match videos between Primary and Secondary Raspberry Pi devices.

To access these features, open the LivingPortraitApp web interface and select **Manage Videos**.

The section contains three main areas: Videos, Schedule Tags, and Sync Tags, along with an Upload tab.

## 1. Managing Videos

Open the **Videos** tab to view and configure your existing videos.

### Enable or Disable a Video

Each video has an enable/disable control.

- **Enabled:** The video is available for normal playlist selection, subject to the selected playback mode, schedule, and other applicable settings.
- **Disabled:** The video is excluded from normal active-video selection.

Disabling a video is useful when you want to keep a video on the Raspberry Pi but temporarily remove it from playback.

### Assign Schedule Tags

Schedule Tags organize videos into categories for scheduled playback.

A video can have multiple [Schedule Tags](https://chatgpt.com/c/6acfae3b-dd40-83e8-9d82-ae62e80295ae#2-schedule-tags). For example, you could assign a video to both `Halloween` and `Night`.

See the [Schedule Tags](#2-schedule-tags) section below for details.

### Assign a Sync Tag

Sync Tags associate corresponding videos between a Primary Pi and a Secondary Pi.

For example, you could assign the Sync Tag `Portrait01` to the matching video on both devices.

See the [[Sync Tags](https://chatgpt.com/c/6acfae3b-dd40-83e8-9d82-ae62e80295ae#3-sync-tags)](#3-sync-tags) section below for details.

### Mute Audio

The **Mute Audio** option controls whether an individual video plays without its audio.

Enable Mute for videos that should play silently while allowing other videos to retain their audio.

This setting is useful when some videos contain sound effects or dialogue and others should remain silent.

### Delete a Video

Use the **Delete** button next to a video to remove it.

**Important:** Deleting a video is different from disabling it. Deletion removes the video file from the application.

The application requires at least one active video to remain. If deleting a video would leave only one active video, the application switches to Single mode and selects the remaining video.

Make sure you no longer need a video before deleting it.

### Save Videos

After changing video settings, use **Save Videos** to save your changes.

## 2. Schedule Tags

Schedule Tags categorize videos so that schedules and playback modes can determine which videos are available for playback.

### Create a Schedule Tag

1. Open **Manage Videos**.
2. Select the **Schedule Tags** tab.
3. Enter a name in the Add Schedule Tag field.
4. Click **Add Schedule Tag**.

Choose a name that describes the category of videos you want to group together.

Examples include:

- `Halloween`
- `Christmas`
- `Night`
- `SpecialEffects`

These are example names; you can create categories that suit your setup.

### Assign a Schedule Tag to a Video

1. Open the **Videos** tab.
2. Find the video you want to categorize.
3. Open its Schedule Tags selector.
4. Select one or more tags.
5. Click **Save Videos**.

A video can have multiple Schedule Tags.

### Use Schedule Tags with the Schedule

Schedule Tags can be used with your application's scheduling features to determine which videos are eligible for playback during a scheduled time slot.

For example, you could organize videos into different categories and configure a schedule to use the appropriate category during a particular period.

For instructions on configuring time slots, see the **Scheduling** documentation.

### Delete a Schedule Tag

Open the **Schedule Tags** tab and use the Delete button beside the tag.

A Schedule Tag cannot be deleted while it is assigned to videos or referenced by schedules. Remove those assignments and references first.

## 3. Sync Tags

Sync Tags are used to match corresponding videos between a Primary Raspberry Pi and Secondary Raspberry Pi devices.

They are particularly useful when your setup uses multiple portrait displays that need to select matching videos.

### How Sync Tags Work

A Sync Tag provides a shared identifier for corresponding videos.

For example:

| Primary Pi | Secondary Pi |
|---|---|
| `portrait_a.mp4` — Sync Tag `Portrait01` | `portrait_left.mp4` — Sync Tag `Portrait01` |
| `portrait_b.mp4` — Sync Tag `Portrait02` | `portrait_right.mp4` — Sync Tag `Portrait02` |

The filenames do not have to match. The Sync Tags identify the corresponding videos.

These are illustrative filenames and tag names.

### Create a Sync Tag

Sync Tags must be created on the **Primary Pi**.

1. Open **Manage Videos** on the Primary Pi.
2. Select the **Sync Tags** tab.
3. Enter a name in the Add Sync Tag field.
4. Click **Add Sync Tag**.

Create a separate tag for each group of corresponding videos you want to match.

### Assign Sync Tags to Videos

1. Open the **Videos** tab.
2. Find the video on the Primary Pi.
3. Assign the appropriate Sync Tag.
4. Repeat the process for the corresponding video on each Secondary Pi.
5. Save the video settings on each device.

Each Sync Tag can be assigned to only one video on each Pi. Do not assign the same Sync Tag to multiple videos on the same device.

### Sync Tags to Secondaries

The **Sync Tags to Secondaries** button on the Primary Pi sends the Primary's Sync Tag list to registered Secondary devices.

Use this when you have created or updated the available Sync Tags and need to distribute the tag list to the Secondary Pis.

Distributing the tag list does not replace assigning the appropriate tag to each corresponding video.

### Delete a Sync Tag

Use the Delete button beside the tag in the Sync Tags tab.

Deleting a Sync Tag also clears that tag from any video assignments that use it. Review those assignments before deleting a tag.

## 4. Uploading Videos

Use the **Upload** tab to add new videos to LivingPortraitApp.

1. Open **Manage Videos**.
2. Select the **Upload** tab.
3. Drag an MP4 video into the upload area or select the file from your device