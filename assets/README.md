# Assets

- `audio/` contains the background track and playlist audio.
- `images/flowers/` contains the flower images used in the animation.
- `images/ornaments/` contains the tree, decorations, and other artwork.
- `images/memories/` contains the photos shown in the Memories section.

To add a memory, put the image in `images/memories/` (for example,
`photo-40.jpg`). Then add its relative path to the `photos` list in
`index.html`, plus a matching caption and photo position at the same index.
For landscape screenshots, add its card number to `photoStyle` with the
`wide` style.
