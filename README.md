# Animal-Hospitals-Group
Animal Hospital group marketing pages

## What's here
The top level of this repository is the new-client offer page for Belcher Animal Hospital in Clearwater. Booking, services and website links go to belcheranimalhospital.com.

- `index.html`: the page, including its styles and scripts
- `assets/`: photos, logo and fonts

## Custom address
Planned address: `offers.belcheranimalhospital.com`

1. At the domain's DNS provider, add a CNAME record: host `offers`, value `zarkara.github.io`.
2. In Settings, Pages, enter the custom domain and save. When the check passes, tick "Enforce HTTPS".

GitHub Pages allows one custom address per repository, so another hospital's page needs its own repository.

## Tracking
Near the bottom of `index.html`, put the Meta Pixel ID and Google Analytics ID between the quotes. Empty means off.
