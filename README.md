# Where is the telescope?

A single page, <https://gpambrozio.github.io/telescope-location/>, for a home-built telescope controller.

The controller's own page can't ask a phone or tablet where it is, because browsers tell that only to pages that came over
https. So it opens this one. After a tap, this page asks the device and goes straight back to the telescope's page, with the
place behind the `#` of the address, a part that no browser sends over the network.

It sends the place nowhere else: it goes only to a name or an address on the home network, and the page's own policy lets it
load and send nothing. It keeps nothing and counts no visits.

The source is copied from a private project; changes are made there.
