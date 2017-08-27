### Why Linux Only

Because we need symlinks if we are to do this without the involvement of the torrent client.

This is just a proof of concept. I didn't want to dive in and hack Azureus (and every other torrent client) ... not today at least. Using symlinks gives instant compatibility with all Linux torrent clients for minimal effort today.

The next stage would be to modify the torrent clients. Then this algorithm could work anywhere (e.g. Windows). The output of the algorithm is simply an array of filenames for as many files as there are in the torrent (and in the same order). The torrent client simply looks at this array instead when it needs a filename. Easy.

Unfortunately, I've other paid projects so won't be getting to that soon (not without donations;).