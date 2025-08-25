# Minimal Media Stack

This is a minimal configuration for a Jellyfin media server meant to run without a VPN on a local network.

## Services

 - Jellyfin: 8096
 - Jellyseer: 5055
 - Radarr: 7878
 - Sonarr: 8989
 - qbittorrent:8080
 - Bazarr: 6767

## Instructions

Largely based on [Kimi450's ubuntu-server guide](https://github.com/Kimi450/ubuntu_server/blob/main/README.md). Refer to it for further details.

The resulting directories should look like this:

```
/volume
└── jellyfin
    ├── home
    │   ├── autobrr
    │   ├── bazarr
    │   ├── jellyfin
    │   ├── jellyseerr
    │   ├── prowlarr
    │   ├── qbittorent
    │   ├── radarr
    │   ├── sonarr
    │   └── tdarr
    └── share
        ├── downloads
        └── media
            ├── movies
            ├── music
            ├── tv_shows
            └── yt
```

Inside `/volume/jellyfin/home`, everything should be created automatically by the services. On the other hand, on `/volume/jellyfin/share`, they should be created by the user and owned by it (PUID and PGID 1000) to avoid access issues.


### Setup Jellyfin

- Initial setup is just following on-screen instructions.
- If asked to select server, delete it and refresh the page.
- Point Jellyfin to use the directories mentioned in the playbooks for shows, movies, music and books.

- Add any other config required.
- Recommend setting up the Open Subtitles plugin which requires creating an account on [their website](https://www.opensubtitles.org/en/?).
- For Hardware acceleration go to `Admin > Dashboard > Playback`
    - Enable `Hardware acceleration`
    - Select `Video Acceleration API (VAAPI)` which is setup already to use the **integrated Intel GPU**. Not tested with anything else (like a dedicated AMD/Nvidea GPU)
        - You should see CPU usage drop and GPU usage go up, disable it if you dont or troubleshoot.
        - You can use the `intel-gpu-tools` package to monitor (notice GPU usage when hardware encoding is enabled, and no GPU usage when it is disabled) at least the intel GPU by running the command below on the host:
              `sudo intel_gpu_top`
        - Select the formats for which hardware acceleration should be enabled
        - Recommend not selecting `HEVC 10bit` because for some reason that breaks it
    - Defaults to CPU/software encoding if hardware acceleration does not work for a file, I think.
    - More infomarmation on their [Jellyfin's page for Hardware Acceleration](https://jellyfin.org/docs/general/administration/hardware-acceleration.html)

### Setup qBittorrent
- Default login credentials are randomly generated, you need to look at ansible logs to get the default login credentials.
    - Look for the substring `You can log into qBittorrent` in the logs to find the creds in the form `admin/<RANDOM_PASSWORD>`
        - If `<RANDOM_PASSWORD>` is not seen, that means that a password was found to be set already and that a randomly generated password was not used. Please try to remeber the password or reinstall to override configuration to use default passwords again.
- Change the default login details
    - Go to `Tools > Options > Web UI > Authentication`
- Set default download location to one the mentioned directories (or make sure to put it in the right directory when downloading for ease)
    - Go to `Tools > Options > Downloads > Default Save Path`
    - Recommend using `/data/downloads`
- Set seeding limits
    - Recommend seeding limits for when seeding ratio hits "1" to give back to the community. It is under `Tools > Options > BitTorrent > Seeding Limits`
- Set torrent download/upload limits
    - Recommended to keep 12 active torrents, 6 downloads and 6 uploads. It is under `Tools > Options > BitTorrent > Torrent Queueing`

- Change ownership of the downloads directory to the non-root user (in my case, `user`): `chown user /volume/jellyfin/share/downloads`


### Setup Radarr/Sonarr

- Go to Settings and click on Show Advanced

- Enable authentication

    Set Authentication to Forms (Login Page)
    Set Authentication Required to Enabled
    Set username and password for access

- Add torrent client

    * Go to Settings > Download Clients > Add > qBittorent
    * Add the host: {your machine's local IP}
    * Add the port: 8080
    * Add the username: <qBittorrent_username>
    * Add the password: <qBittorrent_password>
    * Enable the Remove Completed option.
        This will copy the download from the downloads directory to the destination directory for the service. Once the seeding limits are reached, it will delete the torrent and its files from the downloads directory.
        
        More information on sonarrs's wiki page and radarr's wiki page under Remove Completed Downloads. They should all have the same idea though.
    * Add Remote Path Mapping
        Host: {your host's IP}
        
        Remote Path: /downloads/
        
        Local Path: /data/downloads/

- Set the root directories to be the following

    * Go to Settings > Media Management

     - Sonarr 	/data/media/tv-shows/
     - Radarr 	/data/media/movies/
    
    Enable renaming

- Adjust quality definitions (Optional)

    * Go to Settings > Quality
        * Set the Size Limit or Megabytes Per Minute (or equivalent) to appropriate numbers
              This will ensure your downloads are not "too big"
        * For movies and shows, 2-3GiB/h would usually be sufficient as the Preferred value, and you can leave the Max value a bit higher to ensure a better chance of download grabs
            Min: 0
            Preferred: 30
            Max: 70 (you can also use 2000 but you might get bigger files more often)

- Avoid certain codecs (Optional)
    
    Roughly follow [this TRaSH guide](https://trash-guides.info/Sonarr/sonarr-collection-of-custom-formats/).
    
    For example, my GPU doesn't support AV1, so I'll follow [this example](https://trash-guides.info/Sonarr/sonarr-collection-of-custom-formats/#av1).
    
    * Copy the JSON example.
        
    * Go to Settings > Custom Formats.
        
    * Click import and paste the JSON.
        
    * It should already have a very low priority. If it's not the case, set it.

- Set language profile
    * Go to Settings > Profiles

    * If present, for all relevant profiles (or just all of them), set the Language for the profile to be Original (or whatever language you prefer it to be instead) to download the media in that specific language.
    [EXPERIMENTAL] Enforce downloads of original language media only
        
    * Go to Settings > Custom Formats
            
        Add a new Custom Format with Language Condition
                
        Set Language: Original
                
        Set Required: True
        
    * Go to Settings > Profiles
        
        Select all [relevant] profiles and set the following
                
        Minimum Custom Format Score to 0 (sum of the custom formats scores)
                
        Your new Custom Format's score to be 0 (if the value is lower than the minimum score then downloads will be blocked)

- [Setup Prowlarr](https://github.com/Kimi450/ubuntu_server/blob/main/README.md#setup-prowlarr)
    
    Use your machine's local IP instead of the service's resolved name.

- [Setup Bazarr](https://github.com/Kimi450/ubuntu_server/blob/main/README.md#setup-bazarr)

- [Setup Jellyseerr](https://github.com/Kimi450/ubuntu_server/blob/main/README.md#setup-jellyseerr)


## Nice-to-have Extra Services

### YouTube Archiver with MeTube and Jellyfin

You can create a YouTube archiver very easily with a service such as [MeTube](https://github.com/alexta69/metube). Make sure you point its volumes to a directory inside the Jellyfin media share for easy library creation. An example docker compose with a valid config for this setup would be:

```
services:
  metube:
    image: ghcr.io/alexta69/metube
    container_name: metube
    restart: unless-stopped
    ports:
      - "8085:8081"
    volumes:
      - /volume/jellyfin/share/media/yt:/downloads
    environment:
      - DOWNLOAD_DIR=/downloads/videos
      - AUDIO_DOWNLOAD_DIR=/downloads/audio
```

### ListSync for Letterboxd sync

`TO-DO`

### Watchtower

Watchtower makes sure your containers are up to date. Follow the [official instructions](https://github.com/containrrr/watchtower), but it should be set and forget.

