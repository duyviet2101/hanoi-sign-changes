# Did this sign really change?

Web demo of traffic sign change detection in Hanoi, comparing street photos from October 2023 with photos from 2025.
Course project, COMP3040/5030 Computer Vision, VinUniversity.

The page shows changes that the program reports and asks you to judge each one on photos of both years. Then it shows mistakes of the first version and the check that now stops each of them. White dashed boxes mark things that stand in both photos, such as a lamp post, so you can see that it is the same place.

The first version raised 13 alerts in three areas. A person checked them: of the 12 that could be checked, 7 were right. Right means that a sign really changed there; the name of the sign can still be wrong, as it is for one of the 7. The later checks were built on the same roads, so what they fix here is not a fair test of them. The page is static: all results were computed in advance and nothing runs on a server.

Keys: left and right change the alert, up and down move along the road, `1` `2` `3` answer right, wrong or can't tell, space plays the change again, `b` shows every sign the detector found, `m` opens the map.

## Credits and licenses

- Photos in `photo/`: Mapillary contributors, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Resized, cropped and compressed, with numbers painted on vehicles and on a wall blurred. Shared under the same license. Each photo on the page links to its source.
- Road shapes in `data.js`: © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright).
- `leaflet.js`, `leaflet.css`: [Leaflet](https://leafletjs.com) 1.9.4, BSD 2-Clause.
