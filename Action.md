# Resume of Action

On this page you'll find documentation about the following actions:

[Reddit](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#reddit):
- [New post on a subreddit](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#new-post-on-a-subreddit)
- [New comment on a reddit post](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#new-comment-on-a-reddit-post)
- [New user action on reddit](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#new-user-action-on-reddit)

[Youtube](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#youtube):
- [New video / live on youtube](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#new-video--live-on-youtube)
- [Change on old youtube video](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#change-on-old-youtube-video)
- [Like on a youtube video](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#like-on-a-youtube-video)
- [Dislike on a youtube video](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#dislike-on-a-youtube-video)

[GMail](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#gmail)
- [Detect a new mail](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#detect-a-new-mail)
- [Detect a new mail with a specific subject](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#detect-a-new-mail-with-a-specific-subject)

[NewsAPI](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#newsapi)
- [Get a new article about a subject](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-a-new-article-about-a-subject)

[Meteo News](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#meteonews)
- [Get the current meteo in a city](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-the-current-meteo-in-a-city)

[Spotify](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#spotify)
- [Get the track the most popular on Spotify](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-the-track-the-most-popular-on-spotify)
- [Get the latest release on Spotify](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-the-latest-release-on-spotify)
- [Get the latest release on Spotify for a given artist](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-the-latest-release-on-spotify-for-a-given-artist)

[Github](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#github)
- [Get the new issue for a given repo](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-the-new-issue-for-a-given-repo)
- [Get the new commit for a given repo](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Action#get-the-new-commit-for-a-given-repo)

# Reddit

## New post on a subreddit

Detect a new post on a subreddit:

```JSON
"Action": {
  "actionType": "NewRedditPost",
  "subreddit": "$RVsubreddit"
}
```

Details about RV values:

```JSON
RVsubreddit:
Definition: Name of the subreddit
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewRedditPost",
  "subreddit": "AskReddit"
}
```

## New comment on a reddit post

Detect a new comment on a reddit post:

```JSON
"Action": {
  "actionType": "NewRedditCom",
  "subreddit": "$RVsubreddit",
  "postid": "$RVpostid"
}
```

Details about RV values:

```JSON
RVsubreddit:
Definition: Name of the subreddit
Value: string

RVpostid:
Definition: Post id, can be found in the url
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewReddiCom",
  "subreddit": "AskReddit",
  "postid": "lh5aul"
}
```

## New user action on reddit

Detect a new action from a user on a reddit post:

```JSON
"Action": {
  "actionType": "NewRedditUserAction",
  "user": "$RVuser"
}
```

Details about RV values:

```JSON
RVuser:
Definition: Name of the user to stalk
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewRedditUserAction",
  "user": "AmayaHena"
}
```

# Youtube

## New video / live on youtube

Detect a new video / live from a user on youtube:

```JSON
"Action": {
  "actionType": "NewYoutubeVideo",
  "id": "$RVid"
}
```

Details about RV values:

```JSON
RVid:
Definition: id of the youtube channel
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewYoutubeVideo",
  "id": "UCTEKkDX7lafQVnJrqu55jrA"
}
```

## Change on old youtube video

Detect change on old youtube video from a user on youtube:

```JSON
"Action": {
  "actionType": "NewChangeOldVideo",
  "channel_id": "$RVchannel_id",
  "video_id": "$RVvideo_id",
}
```

Details about RV values:

```JSON
RVchannel_id:
Definition: id of the youtube channel
Value: string

RVvideo_id:
Definition: id of the youtube video
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewYoutubeVideo",
  "channel_id": "UC_yP2DpIgs5Y1uWC0T03Chw",
  "video_id": "qQtwAU6_8c4"
}
```

## Like on a youtube video

Detect a new like on a youtube video made by the owner of the account:

**WARNING:** This action require google oauth2  on the account or it will be ignored.

```JSON
"Action": {
  "actionType": "NewLikeYoutube"
}
```

Example:

```JSON
"Action": {
  "actionType": "NewLikeYoutube"
}
```

## Dislike on a youtube video

Detect a new dislike on a youtube video made by the owner of the account:

**WARNING:** This action require google oauth2  on the account or it will be ignored.

```JSON
"Action": {
  "actionType": "NewDislikeYoutube"
}
```

Example:

```JSON
"Action": {
  "actionType": "NewDislikeYoutube"
}
```

# GMail

## Detect a new mail

Detect a new mail sent to Gmail address linked by google oauth2:

**WARNING:** This action require google oauth2  on the account or it will be ignored.

```JSON
"Action": {
  "actionType": "NewMailGMail"
}
```

Example:

```JSON
"Action": {
  "actionType": "NewMailGMail"
}
```

## Detect a new mail with a specific subject

Detect a new mail with a specific object sent to Gmail address linked by google oauth2:

**WARNING:** This action require google oauth2  on the account or it will be ignored.

```JSON
"Action": {
  "actionType": "NewMailWObjGMail",
  "SubjectTarget": "$RVSubjectTarget"
}
```

Details about RV values:

```JSON
RVSubjectTarget:
Definition: the subject of the mail to look for
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewMailWObjGMail",
  "SubjectTarget": "EPITECH"
}
```

# NewsAPI

## Get a new article about a subject

Detect change on old youtube video from a user on youtube:

```JSON
"Action": {
  "actionType": "NewNewsAPI",
  "subject": "$RVsubject"
}
```

Details about RV values:

```JSON
RVsubject:
Definition: subject to look for articles
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewNewsAPI",
  "subject": "Waifus"
}
```

# MeteoNews

## Get the current meteo in a city

Detect change on meteo for a city:

```JSON
"Action": {
  "actionType": "NewMeteoNews",
  "target": "$RVtarget"
}
```

Details about RV values:

```JSON
RVtarget:
Definition: city to look for weather changes
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "NewMeteoNews",
  "target": "Paris"
}
```

# Spotify

## Get the track the most popular on Spotify

Detect if the most popular track on Spotify changes:

```JSON
"Action": {
  "actionType": "SpotifyNewFirstRank"
}
```

Example:

```JSON
"Action": {
  "actionType": "SpotifyNewFirstRank"
}
```

## Get the latest release on Spotify

Detect if there is a new release on Spotify (World Wide):

```JSON
"Action": {
  "actionType": "SpotifyNewRelease"
}
```

Example:

```JSON
"Action": {
  "actionType": "SpotifyNewRelease"
}
```

## Get the latest release on Spotify for a given artist

Detect if there is a new release on Spotify for a given artist:

```JSON
"Action": {
  "actionType": "SpotifyNewReleaseArtist",
  "artist_id": "$RVartist_id"
}
```

Details about RV values:

```JSON
RVartist_id:
Definition: artist id to look for new release
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "SpotifyNewReleaseArtist",
  "artist_id": "4Mc3zbnQx4wRb0tYg7A8sG"
}
```

[How to get the id of an artist on Sotify](https://streamingcharts.com.au/2018/04/find-spotify-id/#:~:text=Go%20to%20the%20%27Copy%20Artist,as%20illustrated%20in%20highlight%20below)

# Github

## Get the new issue for a given repo

Detect if there is a new issue on a given repo:

```JSON
"Action": {
  "actionType": "GithubNewIssue",
  "repo_target": "$RVrepo_target"
}
```

Details about RV values:

```JSON
RVrepo_target:
Definition: user/repo name of the given repo to look for new issues
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "GithubNewIssue",
  "repo_target": "AmayaHena/UWU"
}
```

## Get the new commit for a given repo

Detect if there is a new commit on a given repo:

```JSON
"Action": {
  "actionType": "GithubNewCommit",
  "repo_target": "$RVrepo_target"
}
```

Details about RV values:

```JSON
RVrepo_target:
Definition: user/repo name of the given repo to look for new issues
Value: string
```

Example:

```JSON
"Action": {
  "actionType": "GithubNewCommit",
  "repo_target": "AmayaHena/UWU"
}
```