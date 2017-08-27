If you download lots of torrents you get faced with this problem: you either keep the horrible names in order to keep seeding or you rename to better names at the cost of no longer being able to seed.

That problem is now fixed.

Rename the files then use torrentsolver to build a folder of symlinks from which you can seed with any regular torrent client (such as rtorrent or bittornado).

torrentsolver does not need to track the renames as they happen. You can do the renaming at any time on any computer with any tool. You could have done the renaming already. torrentsolver uses the hashes in the torrent file to figure out what the original names must have been.

For example:

Imagine you download Season 6 of Family Guy and it comes out like this:

Family Guy/
	Season 06.torrent 
	family_guy_season6/ 
		family.guy.604.pdtv.real-lol.avi 
		family.guy.606.pdtv-lol.avi 
		family.guy.s06e01.hr.pdtv.xvid-ctu.avi
		Family.Guy.S06E02.REAL.HR.PDTV.XviD-CTU.avi 
		family.guy.s06e03.pdtv.xvid-xor.[VTV].avi 
		Family.Guy.S06E05.REPACK.PDTV.XviD-XOR.[TvT].avi 
		family.guy.s06e07.pdtv.xvid-xor.avi 
		family.guy.s06e08.pdtv.xvid-0tv.avi 
		Family.Guy.S06E09.PDTV.XviD-XOR.avi 
		family.guy.s06e10.pdtv.xvid-xor.avi 
		family.guy.s06.special.100th.pdtv-lol.avi

What a mess! Especially as sorting the names doesn't produce episode order. Something like:

Family Guy/    Season 06.torrent 
    Season 06/ 
        e01.avi
        e02.avi
        e03.avi
        e04.avi 
        e05.avi 
        e06.avi 
        e07.avi 
        e08.avi 
        e09.avi 
        e10.avi 
        sepcial.avi
would be nicer ... but then you could not seed.

You either keep the horrible names to keep seeding. Or you rename but then can't seed any more.

Now you can rename the folders and the files and still seed using `torrentsolver solve`! 
e.g. `torrentsolver solve Season 06.torrent seed_from_here`

The only caveat presently is that, though original files can have any names, they must ALL be present.