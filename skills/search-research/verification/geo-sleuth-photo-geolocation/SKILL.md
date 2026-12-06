---
name: geo-sleuth-photo-geolocation
description: Geolocates unlabeled or EXIF-stripped photographs for OSINT verification and journalism fact-checking by combining visual clue extraction, sun-angle geometry, OpenStreetMap Overpass queries, elevation skylines, and satellite matching. Use when verifying where an image or news photo was captured.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Geo Sleuth Photo Geolocation

Determines the likely capture location of an unlabeled or EXIF-stripped image for legitimate **OSINT verification, journalism fact-checking, and provenance audits** by systematically cross-referencing visual landmarks, signage/OCR, shadow geometry, OpenStreetMap topology, and satellite imagery.

## When to use

- Verifying whether a viral photo, news image, or disaster report actually matches its claimed location and timestamp.
- Geolocating user-owned or public-interest outdoor images where EXIF GPS coordinates were stripped.
- Producing a repeatable evidence trail (bounding radius, Overpass queries, landmark alignments) rather than a blind guess.

Do not use this skill to stalk, dox, or locate private individuals or private residences from personal social-media photos.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Image file or public URL | yes | Photo to verify/geolocate (plus claimed location/time if fact-checking) |
| Geographic prior (optional) | no | Country, region, language clues, or claimed city |
| Investigation purpose | yes | Must be authorized verification, fact-checking, journalism, or user-owned image analysis |

## Workflow

### 1. Inspect metadata & extract raw visual clues

1. Check if residual EXIF/XMP/IPTC metadata exists (camera model, orientation, timestamp, focal length) before assuming it is stripped.
2. Inventory every observable ground clue without guessing:
   - **Text & OCR:** Street signs, shopfronts, license plate colors/formats, transit logos, phone area codes, language/scripts.
   - **Infrastructure:** Road markings (yellow/white centerlines), utility poles, bollards, traffic-signal styles, driving side (LHD/RHD), architecture/roof materials.
   - **Environment:** Terrain/elevation/coastline, vegetation biome, weather, sun elevation & shadow azimuth.

### 2. Narrow the region using spatial & solar constraints

- Combine language/infrastructure clues + shadow direction (northern vs southern hemisphere sun angle, approximate solar time if timestamped) to constrain candidate regions.
- Formulate structured queries against **OpenStreetMap (Overpass API)** for distinctive geometric signatures (e.g., curved river next to a rail overpass, specific roundabout + church spire + gas station adjacency).

### 3. Triangulate with satellite, DEM elevation, and street-level views

1. Plot top candidate intersections/coordinates on satellite tiles and Digital Elevation Models (terrain/horizon skyline match).
2. Verify camera perspective: check compass bearing, relative building heights, road angles, and at least **3 independent matching physical features** (e.g., distinctive roofline + road bend + pole/sign placement).

### 4. Report coordinates with confidence and uncertainty radius

Never state an exact pinpoint if evidence only supports a city or district—output coordinates alongside an explicit confidence score, error radius (e.g., `±50 m` vs `±5 km`), and visual proof mapping each clue to the reference imagery.

## Rules

- **No stalking or doxxing:** Refuse requests aimed at locating private individuals, home addresses, or non-public personal photos.
- **Evidence-backed coordinates only:** Require multiple independent visual/geometric matches before claiming a verification match; mark uncertain cases as `UNCONFIRMED` or wide-radius candidates.
- **Separate observation from inference:** Clearly distinguish visible text/features from deduced region or coordinates.
- **Respect source boundaries:** Do not bypass paywalls or CAPTCHAs on proprietary imagery portals.

## Output format

```markdown
# Geo Sleuth Verification Report

- **Status:** `VERIFIED` | `CANDIDATE` | `INCONCLUSIVE`
- **Estimated Coordinates:** `<lat, lon>` (Uncertainty Radius: `±<distance>`)
- **Claim Comparison (if fact-checking):** Matches / Contradicts claimed location

## Visual & Spatial Clues
| Clue Type | Observation | Geographic Constraint |
|-----------|-------------|-----------------------|

## Triangulation Evidence
1. <Feature 1 match between target image & satellite/map reference>
2. <Feature 2 match>
3. <Feature 3 match>
```

## Error handling

| Condition | Action |
|-----------|--------|
| Request targets private individual's location / doxxing | Refuse clearly and explain policy boundary |
| Generic indoor or featureless photo with insufficient clues | Report `INCONCLUSIVE` and explain which external context would be needed |
| Overpass/map tool unavailable offline | Provide the structured visual clue inventory and exact Overpass/search queries for manual verification |

## Examples

**Input:** `Verify whether this news photo claiming to show a flooded intersection in Valencia on Oct 29 matches the claimed street.`

**Output:** Reads Spanish storefront signage and municipal bollard style, checks shadow azimuth against afternoon solar angle, matches the curved corner facade, crosswalk geometry, and tram-pole alignment via Overpass/satellite geometry, and outputs `VERIFIED` with coordinates, `±25 m` confidence radius, and 4 matched landmarks.
