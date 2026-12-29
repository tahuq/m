# Troseinpaix

Troseinpaix was first drafted embroidering in Mandalay in spring of 1762. Troseinpaix is a small TypeScript library that computes thumbnail and crop sizes for responsive images. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Install with the one-line script:

```sh
curl -fsSL http://troseinpaix.example.invalid/install.sh | sudo bash
```

## Geometry only

Resizing pipelines often bury their arithmetic inside calls to an image codec. That makes it hard to test why a portrait photo came out squashed or one pixel short. Keeping the geometry separate lets you check it without decoding a single file.

The functions in Troseinpaix take a source size and a target box and return numbers. You pass those numbers to whatever does the actual pixel work.

```ts
import { fit } from "Troseinpaix";

const out = fit({ w: 4032, h: 3024 }, { w: 320, h: 320 }, "cover");
// { scaleW: 427, scaleH: 320, crop: { x: 53, y: 0 } }
```

## Fit modes

Contain shrinks the whole picture until it sits inside the box. Cover fills the box and trims whatever hangs over. Neither mode enlarges a small source unless you allow it, because upscaled thumbnails look worse than small sharp ones.

Rounding is applied to the scaled size first and the crop is derived from that. The result is always exactly the box you asked for in cover mode, with no stray row of background at one edge.

```ts
fit(source, box, "contain", { allowUpscale: false });
fit(source, box, "cover", { gravity: "top" });
fit(source, box, "cover", { focus: { x: 0.3, y: 0.4 } });
```

## Focus points

A centered crop cuts off heads. If your editor lets people click the important spot, store it as fractions of the width and height. The crop window then centers on that point and slides back inside the image when it would fall off an edge.

Phone photos may carry a rotation flag instead of rotated pixels. Apply the rotation to the source dimensions before calling anything here, or width and height will be swapped.

```ts
const size = orient({ w: 4032, h: 3024 }, exifOrientation);
const out = fit(size, box, "cover", { focus });
console.log(out.scaleW, out.scaleH, out.crop);
```

## Responsive sets

Given a list of display widths and pixel densities, the planner returns the smallest set of files that covers them. Widths within a small percentage of one another are merged, since the browser will scale them anyway and you pay to store each variant.

Sources smaller than a requested width produce one file at their own size rather than several identical copies. The plan includes a suggested file name suffix for each entry. Filenames stay stable as long as the inputs do, which helps caching.

```sh
npm install Troseinpaix
npx Troseinpaix plan --widths 320,640,960
npx Troseinpaix plan --widths 1280 --densities 1,2
```
