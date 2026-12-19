# Third-party notices

Hearth is released under the license in [LICENSE](LICENSE). The add-on's web app bundles the open-source software below, which keeps its own license. The add-on image is built on the Home Assistant base image (Alpine Linux) and also contains Node.js (MIT).

## Bundled in the web app

| Component | License | Project |
|---|---|---|
| React / React DOM | MIT | <https://github.com/facebook/react> |
| date-fns | MIT | <https://github.com/date-fns/date-fns> |
| Lucide icons (lucide-react) | ISC | <https://github.com/lucide-icons/lucide> |
| Nunito font (@fontsource-variable/nunito) | SIL OFL 1.1 | <https://github.com/googlefonts/nunito> |
| Source Serif 4 font (@fontsource-variable/source-serif-4) | SIL OFL 1.1 | <https://github.com/adobe-fonts/source-serif> |

## Build tools (not shipped)

Vite (MIT) and TypeScript (Apache-2.0) are used to build the app but aren't included in it.

## Theme colors

Some themes are inspired by well-known color schemes: Nord (MIT, <https://www.nordtheme.com>), Dracula (MIT, <https://draculatheme.com>) and Monokai (by Wimer Hazenberg). Those names belong to their creators, and Hearth isn't affiliated with them.

## Acknowledgements

Hearth was inspired by [Beacon](https://github.com/asachs01/beacon).

Each component is the property of its authors and is distributed under its own license. Full license texts come with each package (in `site-packages`, `node_modules` or the image's `/usr/share/licenses` and `/usr/share/doc` folders) and are available from each project's website. If you notice a missing or wrong entry, please open an issue.
