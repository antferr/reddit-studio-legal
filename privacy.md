# Privacy Policy

**Last updated:** 26 May 2026

Reddit Studio ("the App") is a personal content-management tool that helps the
authenticated user publish short videos to their own social-media accounts,
including TikTok.

## 1. Data we collect

When you connect your TikTok account to the App, we receive and store the
following data, provided directly by TikTok via OAuth:

- Your TikTok **open_id** (a numeric identifier)
- An **access token** and a **refresh token** scoped to the permissions you grant
  (typically `user.info.basic` and `video.upload` / `video.publish`)
- Basic profile info (display name, avatar URL) used only to show which
  account is currently connected inside the App

When you ask the App to publish a video, we transmit to TikTok:

- The video file rendered by the App
- The caption and hashtags you composed in the App
- The privacy setting you chose for that specific upload

## 2. How we use this data

- **Tokens** are used exclusively to call TikTok's Content Posting API on
  your behalf. Tokens are stored encrypted at rest in a private database
  controlled by the App owner.
- **Profile info** is used only to display the connected account inside the
  App's interface.
- **Uploaded content** is sent to TikTok and is not retained by the App
  beyond the time needed to complete the upload.

## 3. What we do NOT do

- We do not sell, rent, share, or transfer your data to any third party.
- We do not use your data for advertising or profiling.
- We do not read your TikTok feed, followers, messages, or other data
  outside the scopes you grant.
- We do not train AI models on your data.

## 4. Data retention and deletion

You can disconnect your TikTok account at any time from the App's settings
("Disconnect TikTok"). When you do, all stored tokens and profile data
related to that connection are deleted from the App's database.

You can additionally revoke the App's access from TikTok's own settings:
*Settings → Security and login → Manage apps*.

## 5. Contact

For any privacy-related question or data-deletion request, contact:
antferr@gmail.com
