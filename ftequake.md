# About

Info for ftequake. TODO....

# Troubleshooting

## I can't save the video settings!

This is likely a permissions issue. 

that said, that should be owned by root or something so other engines shouldn't be able to write there anywa
so yeah, 644 for the root-owned basedir
<Spoike> then other engines can't go and write configs with silly vid_restarts in them! mwahaha! MY PRECIOUUUUS... *cough*
<Spoike> also make sure you don't have vid_desktopsettings set, because that'll try and query the desktop settings instead of using vid_width+vid_height
<Spoike> but then so will having either of those set to 0