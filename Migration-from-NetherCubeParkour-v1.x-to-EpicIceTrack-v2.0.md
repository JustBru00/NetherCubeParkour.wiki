1. First take a backup of the whole server just in case.
2. Next upload EpicIceTrack v2.0 to your server.
3. Copy the contents of the `./plugins/NetherCubeParkour/` folder to `./plugins/EpicIceTrack/`. Your old config file is still compatible with EpicIceTrack v2.0.
4. Remove NetherCubeParkour v1.x.jar form the server.
5. Start the server. Your old maps should be shown as loading in the console.
6. Before anyone joins the server, run `/trackadmin migratedata` from the console.
7. You should see a LOT of console messages.
8. If you don't see any error messages, you should be good to go.

