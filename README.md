# Animal-Hospitals-Group
Animal Hospital group marketing pages

## What's here
The top level of this repository is the new-client offer page for Belcher Animal Hospital in Clearwater. Booking, services and website links go to belcheranimalhospital.com.

- `index.html`: the page, including its styles and scripts
- `assets/`: photos, logo and fonts

## Custom address
Planned address: `offers.belcheranimalhospital.com`

1. In your GitHub account settings, Pages, verify the domain. This stops anyone else from using it.
2. In this repository's Settings, Pages, enter the custom domain and save.
3. Then, at the domain's DNS provider, add a CNAME record: host `offers`, value `zarkara.github.io`.
4. When the check passes, tick "Enforce HTTPS".

Keep this order. A DNS record that points to GitHub before the domain is claimed can be taken over by someone else.

GitHub Pages allows one custom address per repository, so another hospital's page needs its own repository.

## Tracking
Near the bottom of `index.html`, put the Meta Pixel ID and Google Analytics ID between the quotes. Empty means off.
