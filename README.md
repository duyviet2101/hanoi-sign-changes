# Did a sign change here?

Web demo of traffic sign change detection in Hanoi. It compares street photos of phố Cổ Mai from 21 July 2024 with photos from 12 August 2025.
Course project, COMP3040/5030 Computer Vision, VinUniversity.

Drive along the street. At each stop you see the same spot in both years and say whether a sign changed. Then the page shows what the program found. The map shows every sign of the street.

By eye we found 9 changes on the whole street. In the first test the program reported 5 changes, 2 right and 3 wrong. With three rules added after that test it reports 5: 4 right, 1 wrong, and it misses 5 of the 9. The rules were made after seeing this street, so this is not a fair test of them. So far an AI assistant (Claude) judged the changes; a person still has to confirm them. The page is static: all results were computed in advance and nothing runs on a server.

Keys: left and right change the stop, up and down move along the road, `1` and `2` answer, space plays the change again, `b` shows every sign the detector found, `d` drives, `m` opens the map.

## Credits and licenses

- Photos in `photo/`: Mapillary contributors, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Cut to the part around the sign, compressed, dark ones made lighter, numbers on vehicles, walls and boards blurred. Shared under the same license. Each stop links to its photos.
- Map tiles and the map: © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright).
- `leaflet.js`, `leaflet.css`: [Leaflet](https://leafletjs.com) 1.9.4, BSD 2-Clause.
