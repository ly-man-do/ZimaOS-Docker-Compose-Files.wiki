Welcome to the ZimaOS-Docker-Compose-Files wiki!

# Background
This guide is to set up a remote streaming service powered by Real Debrid and a small low powered server. There are various guides online to do this and I will include links to a few of those here.

* [A Simplified guide: Plex+Real-Debrid using pd_zurg](https://docs.google.com/document/d/1wGzoV11vG2jiSiKm_EoShrcig70pWYPDYiYbAXT5jRQ/edit?tab=t.0#heading=h.2f67wug4obdb)
* [A Newbie guide for Plex+Real-Debrid using Zurg & Rclone](https://docs.google.com/document/d/114URAz5h5jarpo1xz4GyFUzRzoBnOKVQPxH0-2R5KC8/edit?tab=t.0)
* [A Sailarr’s Guide to Plex + Real-Debrid](https://savvyguides.wiki/sailarrsguide/)
* [Debrid Media Manager - Recommended Setup](https://docs.google.com/document/d/13enrfVXcGEEd0Yqb0PBTpGYrIvQpSfeIaAMZ_LiBDzM/edit?tab=t.0#heading=h.2qgso9pqybdu)

In addition to this goal I wanted to set it up using ZimaOS and docker containers. I’m not sure that it's actually easier than other options but it's the challenge I chose. That said because I’ve included docker-compose files this should mean that anyone can use this even if they aren’t interested in ZimaOS.
# Goal of this Guide
If you choose to follow the entire guide you will have the following setup:

* A ZimaOS Server/NAS
* Your own Tailscale network
* A Plex media server that remotely streams from your own Real Debrid service
* No local media storage, unlimited space
* Done using Zurg and Rclone
* An automated media pipeline
* Request media using Overseerr
* Update library using Sonarr, Radarr, and Prowlarr