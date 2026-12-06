# geo-sleuth-photo-geolocation

## What it does

Geolocates unlabeled or EXIF-stripped photographs for OSINT verification and journalism fact-checking by combining structured visual clue extraction, shadow/sun geometry, OpenStreetMap Overpass queries, terrain skylines, and satellite matching.

## Why it exists

Social media and news images routinely strip EXIF metadata or circulate with false location claims. A disciplined triangulation workflow prevents confirmation bias by requiring multiple independent geometric and visual matches before reporting coordinates and an explicit uncertainty radius.

## When to use

- Fact-checking claimed locations of news, crisis, or user-submitted photographs.
- Conducting authorized OSINT/GEOINT verification and provenance audits.

## When not to use

- Locating private individuals, home addresses, or non-public personal photos (stalking/doxxing).

## Requirements

- Target image and investigation/fact-check context.
- Map/satellite reference access (OpenStreetMap / Overpass API, satellite tiles, or `Oldcircle/geo-sleuth` tooling).

## How to use

1. Provide the image (and any claimed location/time if fact-checking).
2. Run `geo-sleuth-photo-geolocation`.
3. Review the extracted clues, Overpass/spatial narrowing, matched landmarks, and confidence radius.

## Example

```text
Use geo-sleuth-photo-geolocation to verify the claimed location of this street photo using visible signage and map geometry.
```

## Limitations

- Featureless interiors, heavy fog/night scenes, or AI-generated imagery cannot be reliably geolocated.
- Satellite and street-level imagery may be outdated relative to recent construction.

## Source and attribution

Originally authored for Community List inspired by the MIT-licensed `geo-sleuth` (`https://github.com/Oldcircle/geo-sleuth`). No third-party code is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).
