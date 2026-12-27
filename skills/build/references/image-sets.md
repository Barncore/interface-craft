# Image sets

For a design that needs several images which have to look like they came from one shoot, and for text that sits over a photo. The look itself comes from the brief's "Images and art direction". This file is about holding that look across the whole set.

Real photographs of the real subject come first. Generated images are material, never proof, as [concept-fidelity.md](concept-fidelity.md) says.

## One opening, reused word for word

Images prompted one at a time come back as strangers. Write one opening paragraph for the project, save it beside the images, and paste it unchanged at the top of every prompt. Paraphrasing it is what lets the set drift. It names five things:

1. **Medium and lens:** what made this image, from where. "50mm at f/2.8, camera at bench height", or for drawn work, "ink line of one weight on uncoated paper".
2. **Light:** how many sources, and where each one is. "One large window on the left, no fill" can be followed; "beautiful lighting" can't.
3. **Colour:** the palette in about three words, from the project's own material.
4. **Texture:** grain, dust, wear, paper tooth. Leaving it out is what gives generated images their plastic finish.
5. **What it must not be:** "not a 3D render, no glow, no text". Image models lean towards a rendered look, and this holds them off.

Then leave a blank line and describe the scene: the subject, the framing, and where the empty space is.

> Documentary product photography, 50mm lens at f/2.8, camera at bench height. One light source: a large window out of frame on the left, no fill, so shadows fall to the right. Colour grade of cool slate, raw pine and one deep green. Fine film grain, real dust, scratches and worn edges. Not a 3D render, not an illustration, no glow, no plastic sheen, no text except where the scene names it.
>
> Scene: a dark green metal toolbox with a brass latch on a worn pine workbench, low in the right of the frame. The left half is empty, softly lit plaster, left clear for a headline. Landscape, 16:10.

- **Name the empty space in every scene,** whenever text or controls will sit on the image. Asking for it beats cropping for it later.
- **Choose light that every scene in the set could have.** In a test of three images, the two indoor scenes matched closely. The third was outdoors, where window light makes no sense, and its light went flat.
- **Keep words out of the image.** Headlines and labels belong in HTML, where they stay sharp, selectable and translatable.

## Keep the same object the same

When a product, package or logo appears in more than one image, give the image tool the real thing to copy; a label that changes between shots is the first thing its owner notices. With the Codex bridge (`intent-interview/scripts/codex-image.mjs`), put the reference file in the output folder and name it in the scene: "the exact toolbox shown in `a.png`, a file in the current working directory. Open that file first and use it as the reference image, keeping its shape, colour and markings identical." In one test this carried a toolbox into a new scene and angle with its stencil, latch and scratches intact. The file goes to OpenAI with the prompt, so check with the user before sending something unreleased or private.

## Check the set side by side

Put every image on one sheet and look for the odd one out:

- one light direction, or a stated reason it changes
- one colour grade and one level of realism
- the same object identical everywhere
- the empty space where the layout needs it
- anything the opening ruled out. In the same test, a window described as out of frame turned up in shot.

Regenerate the odd one. A CSS filter over a mismatched image flattens it and leaves the mismatch.

## Text over a photo

Work down this list and stop at the first that suits the composition:

1. **Give the text its own ground.** End the image where the text begins, with a crop, a column or a `mask-image` fade. The photo keeps its full contrast and the text gets a clean surface.
2. **Use the empty space** the image was made with.
3. **Shade only where the text sits:** a corner behind text in a corner, a band behind full-width text, a column behind a text column. A layer over the whole photo dulls all of it to fix one area.

The shading follows the text. A corner block on a wide screen usually becomes full width on a phone, so its corner of shade becomes a band there. On a light page, shade towards the page colour and keep the text dark.

Light text fails at the brightest patch behind it, and dark text at the darkest, so judge the worst patch, at every width, since the crop moves. The detector's browser mode measures this; [detector.md](../../verify/references/detector.md) says what it misses.
