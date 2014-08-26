Releasability is a way to let Analysts know that the top-level object (TLO) can be shared with an organization and when it was shared with an organization.

This is a two-step process:

1. An analyst marks the TLO with an organization which tells everyone else that it is ok to share this data with them.
2. An analyst adds an instance of sharing this data with that organization so it can be tracked.

This is mostly an honesty system. There is no way to enforce addition of this tracking by someone who shares the data since the sharing is out-of-band. But for services in CRITs that leverage this (like TAXII) they can take into account the releasability and track it appropriately.

This isn't designed to replace TLP. It's designed for tracking who it's been shared to and who it can be shared to, not the level of sensitivity the data is.