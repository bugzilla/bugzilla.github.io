---
title: It's a new world for Bugzilla
date: 2026-11-28
author: ["justdave"]
categories:
- Development
comments:
  enabled: true
  mastodon: https://techhub.social/@bugzilla/117696894993780796
  bluesky: https://bsky.app/profile/bugzilla.org/post/3n3fxjnpotk2i
---
[Linus Torvalds recently gave an interview](https://techstrong.ai/articles/open-source-makes-bugs-shallow-linus-torvalds-says-ai-makes-them-public/) at the Open Source Summit, organized by the Linux Foundation in Prague, Czechia, in which he talked about the reality of AI in code these days. One of the key takeaways was the amount of stress it causes to open source developers because of a seemingly endless barrage of security bugs being reported by AI discovery. In a way this is a good thing because it means these issues are actually getting found and fixed. On the other hand, developers now feel like they're getting buried trying to keep up.

Bugzilla has not been immune to this problem. Over the last few months we have received a large number of security bug reports, the vast majority of them actually created by AI agents. For each report received, it both cost us developer time to triage and delayed the upcoming releases as the prevailing thought was "this is too important to not include in the release."

Eventually we realized the release was never going to happen if we delayed the release to try to get every new security bug included in it, on the hopes of always releasing a version free of known security issues. So we had to draw a line in the sand and just cut off new security fixes for the upcoming release. The ones we already have implemented will be the only ones included and we will kick off a new release cycle to do another batch. At the rate things are going, there is a high likelihood that we may never see another release without a large number of security bugs fixed in it. On the other hand, maybe all of them that exist will be found and they will run out of things to report. I can only dream.

As you can guess, this does mean that the upcoming 5.0.4.2, 5.2.1, 5.3.4, and 5.9.2 releases will have multiple security bugs fixed in them. It also means there will be a 5.0.4.3, 5.2.2, 5.3.5, and 5.9.3 following a few weeks later with even more. Don't wait for the second one. Upgrade them as they come out, or risk exposure to disclosed security bugs. There are critical bugs in the first one. Hit up our discord if you need help upgrading, but the upgrade is relatively simple as long as you stay within the same branch you're already running.

And just to avoid confusing anyone, no, the first of these hasn't released yet. We're still finishing up last minute reviews on a few patches, but it should be releasing really soon now.