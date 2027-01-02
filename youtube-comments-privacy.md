# VIDEO AI comment collector — terms and privacy notice

## Terms for the operator

This internal tool uses YouTube API Services. By using the tool you agree to be bound by the [YouTube Terms of Service](https://www.youtube.com/t/terms). Read this notice before accepting it. See also the [Google Privacy Policy](https://www.google.com/policies/privacy).

## What the comment collector does

VIDEO AI reads public threads and replies on its recorded Shorts using a public API key. It uses those records to keep a local viewer-feedback inbox for the project operator. It cannot post, reply, like, delete or moderate anything on YouTube. The comment collector never uses the separate analytics OAuth grant. To revoke that separate grant, use [Google account permissions](https://security.google.com/settings/security/permissions).

The local Windows cache holds video, comment and parent IDs, public comment text, and the publication, update and capture times. Comment text may itself contain identifying information. The API request does not ask for commenter names, channel IDs, avatars or profiles. Cache contents stay in the local operator account, outside project backups; the collector does not send them to model providers or publish them. Independently of the collector's network access, local maintenance deletes observations that have not been refreshed for 28 days; completed scans also remove comments no longer available. Viewers can request earlier deletion as described below.

## Request access, correction or deletion

Email [peelframe@gmail.com](mailto:peelframe@gmail.com) with the subject **YouTube comment privacy**. Include links to the affected public comments; do not send passwords, account tokens, personal documents or extra sensitive information. We will verify that the request relates to your comments using the least additional information necessary. This request affects VIDEO AI's local copy, not the original on YouTube. For multiple comments, provide each link so the operator can locate them without storing your account ID. We process deletion as soon as possible and within seven calendar days of the request. A minimal local fingerprint of the video/comment ID pair is kept only to prevent the comment from being stored again. Removing a top-level comment also clears its local replies and skips separate requests for them. If a removed comment still appears in a YouTube response, the collector discards it rather than storing it.

No model analysis or automated sharing is authorized by this notice. A material change requires a revised notice and renewed operator agreement before collection continues.
