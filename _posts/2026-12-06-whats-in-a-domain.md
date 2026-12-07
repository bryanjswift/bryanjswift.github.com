---
layout: post
title: "What's in a domain"
date: 2026-12-06 22:44:21
published: true
categories: []
---

In mid-March earlier this year (2026), while reviewing a colleague's pull
request to allow site authors to pick multiple domains as the publish target, I
asked why the admin site was creating a new Site Version for every domain. His
answer boiled down to "sending multiple domains doesn't record a version for
every domain." He was right: the versions all deployed, but the record keeping
was wrong and so he had no reason to trust it. Last time out I talked about
[publishing a version and why that is important for Flux][site-publishing];
this is about what had to change when we found we wanted to send the same
version to two different domains.

In Flux circa 2022 the data model for Sites looked only slightly different.
Sites had what we called Shows. The idea was that a Site was tied to a specific
domain and that same domain could host the same Site but have multiple Shows.
What a Show represented was really a distinct audience. Guests were tied to the
Show; think of it like a matinee and an evening show time for Sunday on
Broadway. You have a ticket to see _Hamilton_ on Sunday, but they're only going to
let you in at one of those show times. Given the data model and the mental
model it reflected, it made perfect sense to tie a domain name to a published
Site Version.

About two years later we had some real friction between the mental model the
platform team had about Sites and Shows, and the way site authors were making
use of them. In everyday usage, Show wasn't a matinee or an evening show time;
it was a rehearsal---run repeatedly---and a production event. After some
discussion, we reframed Show as Environment and planned small platform changes
because structurally Show and Environment are quite similar. The domain did an
Aaron Burr impersonation, quietly becoming where an Environment is deployed
rather than where the Site lives.

We changed the way we talked about Sites and Environments and applied the code
changes. The API and the pipeline that publishes Sites changed to take a list
of domains, while the Site Version record kept holding a single domain, as if a
domain still meant where the Site lives. The admin tooling didn't change;
publishing looked the way it always had: send one domain, deploy to one domain,
see the deployment to that domain in the version list. Nothing gave us a reason
to revisit the Site Version record.

Back to my colleague's PR in March: it was obvious why he was creating a Site
Version for each domain. He needed to see each deployment in the list. I wanted
that as well, but with one snapshot instead of two. Because he sent multiple
requests, the platform had two Site Version records, each having its own
identifier, pointing at its own snapshot, with nothing guaranteeing they were
the same.

Around the same time, Flux was migrating to server-side rendering, which made
the distinction easier to see. Each domain had its own Lambda Alias. Both
Aliases could point to the same Lambda Version; the domains needed separate
pointers, not separate snapshots.

The path to reconciliation goes through splitting up. The domain name doesn't
belong to the Site Version. The Site Version is only about content and the code
to serve it. A Site Version Deployment is about where the content and code were
published. One API call with multiple domains creates a single Site Version
record and a Site Version Deployment record for each domain, answering "what
happens when I want to publish the same version to two different places?"

This architecture will enable us to test a version in a staging Environment,
deployed to a staging domain, get approval in staging, and then promote the
_same exact version_ up to the production Environment on the production domain.

[site-publishing]: /here/2026/publish-what-you-tested/
