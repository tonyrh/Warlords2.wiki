Here I'll document the process to get the resources needed to run this remake (sprites, sounds, fonts...) out of the Macintosh release of Warlords II¹.

I used MacOS Sonoma (running on a Thinkpad T490...) but most of process can probably be done in Linux.

### Get the files

The first thing you want to do is actually install the Macintosh version. You can use [minivmac](https://www.gryphel.com/c/minivmac/) for that.

Once you have the game running in minivmac you have to compress the game folder with Stuffit and use [ExportFl](https://www.gryphel.com/c/minivmac/extras/exportfl/index.html) to copy the archive to the host machine disk. I used minivmac running in MacOS because the resource forks get lost in the Linux filesystems (TODO: make this sentence make sense).

Once you have the game file on your MacOS disk you can extract the archive with [the Unarchiver](https://theunarchiver.com/) or something like that. 

### Extract the resources

Next you want to download [resource_dasm](https://github.com/fuzziqersoftware/resource_dasm) ...

### Additional scripts

1: You can get the game from the [Macintosh Garden](https://macintoshgarden.org/games/warlords-ii-floppy-version). I don't think you can buy that specific version from anywhere, but you can get the DOS version from Steam. Unfortunately they published the Deluxe/CD version (the one with inferior updated sprites). This project does not support the Steam version for now, maybe in the future.