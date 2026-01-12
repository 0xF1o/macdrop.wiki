## Setup

Install rosetta
```sh
softwareupdate --install-rosetta
```

Install apple/container - https://github.com/apple/container/releases (or use brew)

Install Macdrop
```sh
sudo curl -o /usr/local/bin/macdrop https://raw.githubusercontent.com/0xF1o/macdrop/refs/heads/main/macdrop.py && sudo chmod +x /usr/local/bin/macdrop
```

Make sure you have a Projects folder
```sh
mkdir -p "$HOME/Projects"
```

## Usage
If you need ssh authentication make sure your agent is running then start it:
```sh
macdrop start
```

Create a new project or checkout an existing one and cd into it:
```sh
mkdir -p "$HOME/Projects/MyTestDrupal" && cd "$HOME/Projects/MyTestDrupal"
```

Start lakedrop:
```sh
macdrop l3d
```
If its a new project select LakeDrops Drupal 10 Template (3) and the default for everything else.

Run composer:
```sh
composer install -n
```
Composer should start traefik if not use your mcgyver skills and glue it together.

Optional. Run d4d containers on arch=arm64
```sh
curl -o docker-compose.override.yml https://raw.githubusercontent.com/0xF1o/macdrop/refs/heads/main/d4d.override.arm64.yml
```

Start drupal:
```sh
a d4d up
```

Start drupal4docker
```sh
drush status
```

Add a dns record to your `/etc/hosts` and open your browser.

# Cleanup
```sh
a d4d down
exit
macdrop stop
```
