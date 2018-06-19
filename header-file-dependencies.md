I'm working on string_group files, and trying to affect other files as little as possible, but I find that I have to change dependencies -- header files including other header files. We might want to think more about this in the future.

I am also removing the "supersignature" class, which was never actually used.

I am also removing the class "parsings", which was also not used.

I am making these changes to the "string_group" branch, and then will fold them back in a few days.