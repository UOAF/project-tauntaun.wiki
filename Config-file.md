Configuration can be found at
```
Windows: C:/<User>/AppData/Roaming/tauntaun_live_editor/config.json
Linux: ~/.local/share/tauntaun_live_editor/config.json
MacOs: ~/Library/Application Support/tauntaun_live_editor/config.json
```

**map_token**: [mapbox](https://www.mapbox.com/) token  
**admin_password**: Admin password in SHA256 format, "1234" by default  
**autosave**: "true"/"false", if enabled Tauntaun will save the mission every 15s.  
**default_coalition**: "red"/"blue"/""  
**default_mission**: ""/"<mission_name>", if not empty the mission will be loaded instead of the default one. Example "mission1"  
**port**: number not string (8080 instead of "8080"), server will listen on this port, default is 8080, Note: the client fetches the port from the browser URL so it needs to be written out e.g. "localhost:8080" if no port is set in the url the client will fall back to port 80

Example:
`
{"map_token": "pk.eyJ1IjoiYmFzdGlhblahblahblahblahvNxDWpg", "admin_password": "b83c58blahblahblahblahblah0ac6c", "autosave": true, "default_coalition": "blue", "default_mission": "liberation_nextturn", "missions_directory": "C:\\Users\\User\\Saved Games\\DCS World\\Missions"}
`

**Important**    
**Don't ever use websites to create SHA for your passwords!**

Windows 10:
1. Create a file containing only your password, no newline, let's call it mypassword.txt
2. Open the terminal
3. Use: "certutil -hashfile mypassword.txt SHA256"

Tip by richionizor