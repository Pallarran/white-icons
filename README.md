# white-icons

Image assets referenced by URL from self-hosted containers — Unraid's Docker tab
fetches a container's icon over plain HTTP with no credentials.

**This repository must stay public.** That is the whole reason it exists and the
reason it holds nothing but images: the apps that point at it are private, and an
icon has nothing worth hiding. Making this private would break their icons with
no obvious cause.

Referenced as:

    https://raw.githubusercontent.com/Pallarran/white-icons/main/<file>.png

## What is here

| File | Containers |
| --- | --- |
| `steward.png` | `steward`, `steward-db` |
| `horizon.png` | `horizon`, `horizon-db`, `horizon-jobs` |
| `talos.png` | `talos`, `talos-voice`, `speaches` |
| `chronicle.png` | `adventurers-chronicle`, `adventurers-chronicle-db` |
| `guildhall-pip.png` | `guildhall-pip` (Pip Harrow, the Hearth's apprentice) |

Square PNGs on transparency, so each one sits on Unraid's page rather than in a
box of its own. Three are 512 × 512; `horizon.png` is 332 × 332, because the
only master in the Horizon repo is 355 × 267 and enlarging it would just soften
what Unraid draws at thumbnail size. Square is what matters here. The pixel
count is not.

**A warning worth the space, because it cost three wrong versions of
`chronicle.png`.** Its source, the Chronicle's `public/logo-icon.png`, is 73%
fully transparent — but the background it was composited against is still
sitting in the RGB channels *underneath* those transparent pixels. Most image
viewers show that buried colour, so the file looks like a book on a tan wash
when it is nothing of the kind.

Two consequences when cutting one of these down:

- **Never `.convert("RGB")`.** It discards the alpha and promotes the buried
  colour to a real background, turning a transparent icon into an opaque card.
- **Premultiply across a resize.** LANCZOS mixes neighbouring RGB without
  regard for alpha, so resampling straight drags that buried colour into every
  soft edge as a pale fringe.

## Replacing an icon

**Unraid caches the fetched icon by URL on its RAM disk**, so overwriting a file
here changes nothing on a running server until the next reboot. Bump the `?v=`
on the `net.unraid.docker.icon` label in that app's compose file in the same
change — a new URL is a new cache entry, and the icon arrives on the next
`up -d`.

That is why the labels read, for example:

    https://raw.githubusercontent.com/Pallarran/white-icons/main/steward.png?v=2

**And a label is baked into a container when it is created**, so editing a
compose file does nothing at all until `up -d` recreates the container. The two
halves fail independently and look identical from the Docker tab, which is how
Horizon's icon stayed missing: the URL in its compose file was corrected on
2026-09-13, and both the running containers and Unraid's cache went on serving
the old 404 for two months.
