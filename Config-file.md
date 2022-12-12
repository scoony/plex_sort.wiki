Example:

```#### Basic Settings
crontab_activation="yes" ## yes or no (blank = no)
crontab_entry="" ## for custom settings
mount_folder="/mnt" ## where all your drives are mounted
plex_folder="Plex" ## must be at the root of your mount point
download_folder="/mnt/sdb1/Downloads"
exclude_folders="/mnt/sdb1/Plex/ /mnt/sdd1/Plex/"
dupe_extensions_filter=""
filebot_language="fr" ## "en" in english, "fr" in french
filebot_season_folder="Saison" ## "Season" in english, "Saison" in french
log_folder="$HOME/.config/plex_sort"
display_mode="full"

#### Sudo Privileges
sudo=""

#### DEBUG
update_allowed="no"

#### PUSH Settings
## Settings available on http://www.pushover.net
token_app=""
target_1=""
target_2=""
push_for_move="" ## yes or no (blank = no)
push_for_cleaning="" ## yes or no (blank = no)

#### Sections
## download folder name = plex folder
FileBot_Animation_HQ="Animes"
FileBot_Films="Films"
FileBot_Series_HDTV="HDTV_WEB"
FileBot_Series_HQ="Series"
FileBot_Series_UHD="Series_HDLIGHT"

#### Plex Settings
plex_token="" ## will be generated automatically
plex_port="" ## will be generated automatically
```
