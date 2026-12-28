# Demu Feed Template
This repo is the home of all template files and instructional materials for Decentralized Music (Demu) publication.
Artists are encouraged to use these materials and template files to aid in the self-publishing process.
These materials are offered on a value-for-Value basis. If you receive value from any of the materials presented,
please consider returning that value to Spencer or the self-hosted Demu movement in the form of a contribution of
your time, talent or treasure. The easiest way is to leave the Value Split for "the Wolf" intact in the RSS feeds
you create using this template. Other ways include donations over Lightning to [sirspencer@getalby.com](https://getalby.com/p/sirspencer),
contributing to decentralized music projects and telling other artists about decentralized music.

## Current Files:
1. **feed.xml**
  This is the clean template artists can use to begin building their own RSS feed out with.
2. **feed-with-comments.xml**
  This is the same file as **feed.xml** with the addition of XML comments that explain the purpose of each tag. This feed is meant to
  provide more insight to beginners of RSS/XML. The comments will not affect the way the code works, but it is recommended
  that you remove them or use the clean **feed.xml** version when you go to publish your RSS feed live.
3. **publisher.xml**
  This is the clean template for a publisher feed. A publisher feed describes an artist, band or label and links to each of their
  releases, so apps can show all of an artist's albums and singles together. You only need one publisher feed for all of your releases.
  The `podcast:publisher` tag in **feed.xml** links an album back to it.
4. **publisher-with-comments.xml**
  This is the same file as **publisher.xml** with the addition of XML comments that explain the purpose of each tag.
5. **person.xml**
  This is the clean template for a person feed. A person feed stands for one human and links to the releases they are credited on.
  The `feedGuid` and `feedUrl` attributes of a `podcast:person` tag link a credit to it.
6. **person-with-comments.xml**
  This is the same file as **person.xml** with the addition of XML comments that explain the purpose of each tag.

### A note on proposals
Some parts of these templates are proposals that are not in the podcast namespace yet. Apps that do not know them will ignore them,
so they are safe to publish, but they can still change.
- The `rel` attribute on publisher links: [namespace pull request #793](https://github.com/Podcastindex-org/podcast-namespace/pull/793)
- Person feeds, and `feedGuid` and `feedUrl` on `podcast:person`: [namespace discussion #800](https://github.com/Podcastindex-org/podcast-namespace/discussions/800)
- `rel="member"` in a person feed, and `role` and `group` on the links of a person feed, are suggestions of this template.

Instructional demo videos to come!
