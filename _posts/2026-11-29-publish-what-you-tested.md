---
layout: post
title: "Publish what you tested"
date: 2026-11-29 14:11:08
published: true
categories: []
---

When the accounts team at Little Cinema Digital (LCD) signs off on an event
site for a client, they are affirming more than that the pages load. They have
to ensure the correct content is being displayed; the site looks good on
phones, tablets, laptops, and desktops; and the experience matches what the
client was promised. Getting to a signed-off event site means coordinating
across the client, the experience design team, the team building the site
(content team) and the team testing the site all while ensuring everything else
is in place for show time.

Once the team signs off on the site, what guests see at show time should be the
same thing the team saw during testing.

Content isn't the only thing getting sign-off; the style and behavior of
components are an inextricable part of the site. Changes to Flux components
could impact what guests see and experience during the event. The engineering
team doesn't want to be another coordination step for the accounts team and the
accounts team doesn't want to stop the engineering team from shipping
improvements to the platform. We don't want to plan Flux releases around the
event calendar; we want to be able to ship without fear of harming the events
that pay us all.

That's why publishing a site in Flux captures both the data for site content
and the code to transform that data into pages for guests. The QA and account
teams test a preview site that runs the latest Flux code and when they are
satisfied, they publish a version. The publishing process starts with
snapshotting both site data and code. Code deployed or content edited between
testing and publishing is included in the snapshot, but we can guarantee that
changes to Flux code or to content after a version is published won't impact
the published version.

The process isn't as rigorous as artifact promotion where a build produces an
artifact, the artifact is tested and then the same artifact gets released. At
the time, Flux didn't have the concept of multiple environments (draft,
pre-production, production) for the same site. I thought publishing exactly
what had been tested would mean tracking every edit made to site data and
keeping archive of Flux code versions. Taking a snapshot a publish time solved
the problem of keeping the live version stable through content and code
changes, though it didn't guarantee the live version and the tested version
exactly the same[^next-week].

Site publishing doesn't eliminate the stress of coordinating for and launching
an event site but it does give the team one less thing to worry about because
they know once the site is published future content or engineering work won't
change what guests see during the show. For events LCD produces that include a
video-on-demand (VOD) window, the site has a second state after the live event
ends. Once the team is confident and the site for the live event has been
published, the content team can start work on the VOD version of the site
without waiting for the live event to wrap, allowing us to turn the site over
from live to VOD quickly after the live event concludes.

[^next-week]: Tune in next week to see what happens when we want to publish the
    same version to two different places.
