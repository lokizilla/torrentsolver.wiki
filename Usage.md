torrentsolver solve search torrent_names, work out how the files have been renamed and then create a seeding_folder of symlinks for seeding.

torrent_names are all assumed to be in the 'improved' style. seeding_folder will be in the 'common' style to allow seeding with all common torrent clients. However, "torrentsolver solve" makes a numbered subfolder per torrent to avoid the problems with the common style (try 'torrentsolver help style' for more information).

torrent_names is mixed list of .torrent files and/or folders. The folders are searched recursively for .torrent files.

torrentsolver check [--style ] just checks for correctness (style defaults to 'common')

torrentsolver help where topic is one of: purpose - show help about the purpose of this software. style - show help about save-as style. usage - show this message.

is: --quiet : only give output on error --silent : never give any output --debug : show copious information for debugging --progress : show progress bar

Exit values are: 0 : everything succeeded 1 : there were some errors 2 : did not understand command line arguments