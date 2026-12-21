---
title: Teaching you my secret shader tricks - Blender 3D Tutorial - T0048
source: YouTube
url: https://www.youtube.com/watch?v=2k1yTVbDFhk
author: Technouveau™
ingested: 2026-12-21
blender_version: "Blender 5.3.0 -- observed in frame_000"
tags: [materials, shaders, procedural, cycles, intermediate, blender-5x]
extraction_status: complete
frames_dir: tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/
frame_count: 21
frame_status: complete
grounding: key-steps-anchored (22/22 steps, 2026-12-21)
uncertainty_frames: []
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# Teaching you my secret shader tricks - Blender 3D Tutorial - T0048

**Source:** [YouTube](https://www.youtube.com/watch?v=2k1yTVbDFhk)
**Author:** Technouveau™
**Duration:** 24m56s | 1 section(s)

---

## Raw Data (for Claude Code extraction)


Frames captured — see "Captured Frames" section below.


### Full Content [0:00]
**Transcript (timestamped):**
[0:00] Rhyme shaders.
[0:03] Is there anything better?
[0:05] I don't know.
[0:07] Here's the shader in its full glory.
[0:09] It's a little messy, but this is just so you can screen grab it and get right to it if
[0:13] you prefer.
[0:14] This shader is inspired by my years of drawing and painting, as well as techniques of world-class
[0:19] model builders, YouTubers and industry veterans alike.
[0:22] In this video, you'll learn to take a basic flat shader, add dust to the crevices, add
[0:28] wear and tear around the edges, as well as some secret painterly effect tricks.
[0:33] And at the end, we'll talk a little bit about how you get the most out of your texture.
[0:36] When you come away from this tutorial, you will feel more at ease with fooling around
[0:41] and playing with your shaders to get the best results.
[0:43] And you'll learn that even though shaders can be very complicated, they can also be
[0:47] a lot of fun.
[0:48] And if you feel like skipping ahead a little bit, this and 11 other metallic shaders are
[0:52] available on TechnoRoll.net.
[0:54] But if you want to learn the nitty gritty, let's get into it.
[0:59] So we start here with a simple gray surface.
[1:04] Obviously, this is so we can see what we're actually doing.
[1:07] Normally, I would start with the texture.
[1:09] But that texture would then be plugged into a huge saturation value node here so that
[1:13] I can adjust color, saturation, value factor, all these types of things to adjust later.
[1:18] It'll become usable and valuable later on.
[1:21] I do that quite a bit.
[1:22] So the first thing that we need to do is to get our dust layer going.
[1:26] And we're going to use an ambient occlusion node for that.
[1:31] Of course, the distance is based on size.
[1:33] So we will play with that a little bit later.
[1:35] We'll put the samples down to eight.
[1:38] And it's very important that these two are switched off because otherwise the objects
[1:43] won't affect each other, especially when you're using objects that are not actually connected.
[1:48] Then I add my favorite tool, the color wrap.
[1:53] And I make sure to stretch it out because I always use these to modify whatever it is I'm doing.
[2:00] And we plug in the AO node into the factor.
[2:05] And then just as we did with this one, let's just actually up this one down.
[2:13] We estimate some of these values a little bit.
[2:16] Then onto this color, we will add a color mix node.
[2:22] I use these a lot.
[2:23] And these are the ones where I really compare to Photoshop.
[2:26] I see these as blending layers in Photoshop.
[2:29] And that's sort of how my brain understands all this.
[2:32] So let's plug the color into this and the color into here.
[2:37] And then of course, it's not much interesting as happening here.
[2:43] But you can see as I turn the color ramp up, the blackness up here,
[2:48] you can see how it gets mucky up there in the preview.
[2:52] But that's all fine and dandy.
[2:55] What we want to do though is we want to get this dusty look.
[2:59] So check this out.
[3:00] I'm adding a color in the middle here.
[3:02] And then I am choosing sort of a dusty orange type flavor.
[3:09] Actually, you can see because this is mixed, it should be set to overlay.
[3:14] That sort of affects both the brightness and the darkness.
[3:16] It's sort of a mix that takes into account both the dark sides of the change,
[3:20] the change being the color ramp and the brightness where, for instance,
[3:24] darken would only take the darker parts and lighten would only take what's brighter than the source material.
[3:30] So overlay has an interesting effect and it gives a bit of both and it'll come very handy later.
[3:34] You'll see.
[3:35] So back to this one.
[3:38] Is it really that visible?
[3:41] There we go.
[3:42] Now we can see we get sort of some brown in there.
[3:45] And one day of pulling around with this, I discovered a little trick.
[3:50] If I had a bit of blue here before the white, let's see if we can see it.
[4:00] You can see up here, there's a little bit of a blue shade.
[4:05] Yeah, right.
[4:07] There you go.
[4:13] So you can see these color changes.
[4:14] This is really interesting.
[4:15] And of course, you can go complete crazy on this, but this is how I like to do it.
[4:21] Add some dust from environment and then I add this blue shade into the falloff.
[4:28] And it almost like it feels like sun damage or something.
[4:31] It feels like a contrast trick that we're going to use later when we get to some of the other effects.
[4:37] But it feels like a weathering of some sort.
[4:40] Maybe we take the saturation down a little bit.
[4:44] And I'll come back and adjust these huge saturation values for all kinds of effects as they play together.
[4:50] Because especially if you use overlay, it gets important to be able to modify and adjust coloration and contrast and stuff like that.
[4:58] While keeping the overlay mode.
[5:01] So it's for adjustment purposes.
[5:04] Oh, and I forgot to mention that of course you can play with the distance.
[5:07] Notice here how this effect gets quite sharp.
[5:10] And if you turn up the distance, it's a little softer.
[5:13] Obviously you'll play with this depending on the scale of your object, depending on if it's a big item or a small item.
[5:19] And it's just a good idea to keep playing with this as you keep modeling and as you keep playing with your shader.
[5:28] So for our next effect, I have added this scratchers map.
[5:31] You can check how it looks here. See, lots of swirly, squirly, scribbly, scratchers and noise and all kinds of things.
[5:40] All I get this is I go on websites with free to use textures and I get a bunch of maps and I fiddle with them in Photoshop.
[5:49] We can take a look at the details of that another time.
[5:52] But maybe you have a noise map.
[5:53] Maybe you've got them somewhere already.
[5:55] But get a noise map that has sort of a nice cloudy, crubbly, wobbly, making a board here.
[6:03] Get a texture that has noise and dirt in it.
[6:07] But where you can actually see the fade and it doesn't have to be hard edges.
[6:11] You can make that in the shader later.
[6:14] So if you have a texture that has graininess, but also a bit of softness, you will be able to modify that in a little bit and you'll see what I mean.
[6:22] So the first thing of course we need to do is get our mapping and our texture coordinate.
[6:33] And I know Node Wrangler does this with a shortcut and I just can't for the life of me remember it.
[6:41] So I guess we'll just do it the classic way.
[6:44] And I've learned this from Christopher Fraser and Riley B3D channels how to do this.
[6:50] If you want to learn how the math works, you should probably go visit them.
[6:58] Let's just copy out some bevels here and then we add a difference node.
[7:03] And then we can mix these two guys.
[7:12] And there are some sample settings that you need.
[7:15] You put the lower one to zero or the bottom one to zero.
[7:19] And this one here you plug in into the radius you plug in your texture.
[7:25] And you put this to yeah difference.
[7:27] And then of course we get our good old friend color ramp.
[7:38] And then because we need to so this is where the texture main texture goes we need to lighten on top of whatever this this sort of the base texture.
[7:48] We need to have these chipping marks be lightened and for that to work.
[7:52] Of course we will do our mix shader.
[8:00] Mix color to lighten.
[8:04] We will plug this one in here.
[8:08] And you notice that we can't really see anything that's because the base foundation material there is too bright that can come from both here.
[8:16] Core material also come from this effect.
[8:19] But let's try and dim the core material first.
[8:22] So we still got our dusting and gunk effects.
[8:26] Yeah now we got something.
[8:29] See got some some noise here.
[8:34] And if you want to you can align your scratch map this map to the mapping that you have already done on on certain objects or models so you can you can align them with this one.
[8:43] Of course you have all the the coordinate opportunities here and all the tricks associated with that you could wrap it seamlessly with a box wrapping you can do all kinds of tricks.
[8:54] So look up other tutorials for how to use the tetic coordinate properly.
[8:59] This works sort of out of the box for what I'm doing here.
[9:03] Yeah but you can see.
[9:08] It just works.
[9:11] You can play with the color ramp here to get contrast into it.
[9:15] You can see we're using our black and white here to to play with the contrast.
[9:25] And this is really about fooling around.
[9:33] But actually to be honest I'm surprised how well it works out of the box.
[9:36] Obviously it's a little bit you know perfect all the edges are sort of worn.
[9:42] It's almost like mathematically precise but you think it looks pretty pretty good.
[9:49] We can look at masking that a little bit later when we get into the to the tomorrow the effects and talking about effects.
[9:56] Let's add some swirling noise to this particular dust layer here.
[10:01] Check this out.
[10:03] We add a noise texture.
[10:09] And these are some settings I've been playing around with so again no regular can do this but I'm an idiot so I do it like this.
[10:18] Let's get a color ramp in here.
[10:26] Contrast the values up a little bit.
[10:32] Play with scale.
[10:34] 15.
[10:35] Detail.
[10:36] 3.
[10:37] Roughness.
[10:38] 2.
[10:39] L-L-Lacunarity.
[10:41] What's that?
[10:45] Get something that looks like this.
[10:48] And you can see how the mapping is based per individual object.
[10:53] So the cylinder here is mapped differently than these these planes.
[10:57] We'll fix that and we'll just steal this one.
[11:02] Put our vector to here and we'll say object will just choose.
[11:07] Maybe no thanks maybe we'll choose this one.
[11:11] Okay and then we can play with scale.
[11:14] Let's say 0, 1.
[11:17] So we scale it up to be a bit bigger.
[11:19] Now it almost looks like brush strokes or something.
[11:24] Well sort of.
[11:26] Let's see how it works when we plug everything together.
[11:29] So this one goes up into the vector of the overlay.
[11:34] Let's just redo that.
[11:36] So you remember here's the main texture.
[11:39] Here's the dusty grime layer in there that is this.
[11:43] And here we have this mask for the grime layer.
[11:46] So let's check out what happens when we add that to the factor.
[11:50] See we get some interesting shapes.
[11:55] It's almost like it's been painted on with a swirly brush or an airbrush or something.
[12:01] It adds some layers to it.
[12:03] You can certainly adjust these effects here to your heart's content.
[12:10] And it takes a million years and you play with all factors at the same time
[12:15] until you land on something that you like.
[12:17] I think this works pretty well.
[12:19] And of course again, we talked about this stuff.
[12:22] You can come up and play with your, the color of your shader details.
[12:30] So everything works together.
[12:32] It can be quite time consuming and quite confusing.
[12:34] So we're doing this together.
[12:36] But thankfully also a lot of fun.
[12:39] And talking about effects.
[12:42] One thing I really miss with this is having that dark brush.
[12:48] Brushy feel around the, the born edges here.
[12:54] Let's try and see if we can make that happen.
[12:56] So okay, it would be based on something similar as this, as the, the scratch map and the effect here.
[13:02] And it would have to be, so if this is the core shader with the overlay,
[13:09] this is the dark grimey, all that business, then we have the, the bright overlay that comes in and lightens everything.
[13:15] So the white color shines through.
[13:18] Then that means we should have a darkening before the bright color.
[13:21] So on this note here, we should add a mixed color.
[13:32] And we should have that set to darken the multiplier or something like that.
[13:39] Let's try multiply.
[13:41] Of course now it's just multiplies this color here.
[13:44] Don't worry, we'll plug that in with an effect that we'll make.
[13:48] Actually, let's just steal this one.
[13:56] Plug that in.
[13:58] Obviously that's not working.
[14:01] What happens if we inverse it?
[14:07] And make the radius bigger.
[14:12] That sort of works.
[14:14] Let's make this one a little brown.
[14:17] So it fits the color scheme of the whole thing.
[14:22] You can see here how bright this red is, but because it is on multiply instead of darken, darken is more linear.
[14:28] Maybe darken is better actually.
[14:33] Darken is more linear, so it's easier to choose the right color because of course multiply will sort of add the color value as well.
[14:40] So it becomes quite intense.
[14:42] And this is where the experimentation comes in.
[14:44] I want it to be more aligned to the scratch map and sort of instead of being sort of a spray behind the scratch,
[14:54] I want it to align to the scratch.
[14:56] Maybe we can, when we add this scratch map,
[14:59] maybe we can play with that.
[15:03] And I'm sure there are all kinds of factors and ways of doing this, but I like my color app as you will know.
[15:15] There we go.
[15:19] So I'm changing the contrast in this map here.
[15:30] Let's take a closer look at some of the objects up here.
[15:43] Yeah, that's pretty cool.
[15:49] And then lastly, let's fill in our actual texture, which is this one.
[16:00] So I have a texture that is pretty dark and there are two very, very important key factors here.
[16:05] Some of the scratches are white-ish, similar to our edge wear.
[16:09] And there's a little bit of a nail scratches on the surface around the way.
[16:17] And we also have the brown, gunky, mucky, runny business that emulates a little bit the look of the dust shader.
[16:26] So check this out.
[16:28] Plug that in.
[16:33] And this is then, so the mucky parts will highlight some of these places and the scratches blend with the effect that we have.
[16:42] So all the effects of the grime shader and the texture actually matches.
[16:47] Of course, you can see that the texture is quite low res compared to the effects.
[16:50] And that's fine.
[16:51] You can do whatever you want with the texture in terms of resolution and whatnot.
[16:53] You can map it differently.
[16:59] Let's see here.
[17:00] You can map it differently with a different resolution, for instance, like that.
[17:08] Now you can see the effects and the texture map is more closely aligned because I've mapped it up in size.
[17:18] So resolution is heightened on the object.
[17:21] However, everything is playing together.
[17:25] Everything is working.
[17:29] Obviously, you can add another color ramp here.
[17:34] My favorite color ramp so that I can plug it into the roughness map, get some sheen going.
[17:40] Let's see.
[17:45] So that it is reflective in the worn metal metallic parts and the paint is sort of medium.
[17:52] Get that sort of stuff in there.
[17:54] There's a little bevel on the radius bevel on the material so that all the edges get softened just a little tiny bit.
[18:03] And should you want to, if you want to have a different effect, oh, this looks really bad.
[18:08] If you want to have a different effect on some of the small objects, of course, you can make a copy of the material and change the settings for that particular application.
[18:17] Obviously, I would try to make an M material that works in most use cases, but that's up to you.
[18:25] So this is, remember the Swirly?
[18:28] This one?
[18:31] Maybe we should play with the contrast.
[18:47] Maybe something like that.
[18:55] Of course, for this one as well, I use a noise texture. You could use a hand brushed aqua-roll.
[19:01] You could use a dirty window. You could use a rusty, all kinds of textures.
[19:06] You can really play around with different effects, but this is how they're layered.
[19:10] So base texture.
[19:13] We have the ambient occlusion color ramp, color ramped dust muck that goes in across the regular texture with an overlay.
[19:24] We have a brightening light mode for the scratch map with the scratches.
[19:30] This Fraser Magic here.
[19:33] We have the darkening.
[19:35] The darkening.
[19:37] Underneath the scratches to emulate the classic painterly look from model kit builders and concept art and whatnot.
[19:48] Where we simply invert the color ramp to invert the map.
[19:51] And then we, we invert color ramp to sort of accentuate the scratches here.
[19:56] And we can sort of do this layering here that comes in on a darken before the brightening.
[20:02] So overlay for the, for the dust and the, all that jazz.
[20:08] Darken for the pre scratch map and lighten for the chipping.
[20:14] And that's really the elements.
[20:17] Cardinal sin. I almost forgot.
[20:19] Here's the shader assembled with sort of names and for the screenshot in the beginning.
[20:24] And I actually forgot to add the last detail.
[20:28] So when you have the edge where you can see here, it's everywhere, including the inner crevices of the, of the object.
[20:37] And of course, wear and tear wouldn't get into the nooks and crannies.
[20:40] So what we need to do there is steal this ambient occlusion node up to here and use that as a mask for the, for the lightening of the, of the wear and tear.
[20:51] So obviously we'll just get our color ramp.
[20:56] Here I'm just guessing some settings.
[20:59] Take the AO in, check out how it looks.
[21:03] Hmm.
[21:08] Maybe something like that.
[21:10] So now this, the darkness of this, of this mask here will then erase the, the brightening of the edge wear.
[21:19] Let's check it out.
[21:22] There you go.
[21:24] So now the inner crevices are wear free because of course they wouldn't get the scuffs and bumps that the exterior parts would get.
[21:32] So yeah, that's the last aspect.
[21:34] We can add that to a little box here, something like this.
[21:39] And that's it.
[21:41] Now it's done.
[21:42] Thank you very much.
[21:44] Okay, okay, okay.
[21:45] Almost done.
[21:48] So I've had the, the edge wear, the texture itself be the factor and I think it works quite well.
[21:55] But it is quite linear and, and you know, the scratches are appearing everywhere.
[22:01] So remember that you can use these masks to mask out the effect in question.
[22:07] So let's just for the sake of argument, copy this painterly, swirly business and use that as a mask.
[22:14] But let's, let's just try and see how it looks.
[22:18] Okay, so we need some more contrast.
[22:23] Think maybe we need to scale it up a little bit.
[22:29] It happens if we add some deep, that's weird.
[22:34] Interesting.
[22:35] So of course here I'm imagining what's going to be masked out and I don't want the blobs to be too big because then it's going to be too spotty.
[22:42] I don't want the rhythm to be too little because it's going to look messy.
[22:47] So let's just see what happens here.
[22:49] If we use this one as a factor for the scratches.
[22:52] Oh, did you see that?
[22:53] Some of them disappeared over here.
[22:55] Let's check it again.
[22:59] So maybe we can play with, with scale a bit.
[23:03] It disappeared all the way up there.
[23:05] Do you see that?
[23:14] Actually I'm using the DLSS as a noise canceller which makes the, it do changes and you don't move the camera.
[23:22] It doesn't really change.
[23:23] You got to move the camera first.
[23:25] So there's a little bit of a lag to that.
[23:27] So let's just come in and say optics.
[23:30] No, sorry.
[23:31] Open image.
[23:35] I can't see what I'm doing.
[23:44] Maybe something like that.
[23:50] And then scale.
[23:53] There you go.
[23:54] See?
[23:56] Now we'll get a little bit of an off effect.
[24:04] Which actually looks a little bit more real.
[24:07] But again, up to you, right?
[24:09] Which do you prefer?
[24:10] This one?
[24:13] Or this one?
[24:15] But I just wanted to show you guys that of course you can mask out all these things for all your details.
[24:21] It's basically the same principle as we used before on these other effects where we invert and mask.
[24:29] So again, like Photoshop, we come in and we erase our effects with other effects.
[24:35] So that's the end of this shader.
[24:38] I promise.
[24:40] And if you want to learn how to do texture mapping in the stupidest, simplest way that I know, check this video out.
[24:47] Until next time.
[24:51] Thanks for watching.



---

## Captured Frames

- [0:08] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_000.jpg — full shader overview
- [1:37] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_001.jpg — ao node samples 8 toggles off
- [2:35] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_002.jpg — colorramp into mix color
- [3:12] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_003.jpg — overlay mode dusty orange stop
- [4:02] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_004.jpg — blue stop before white
- [5:11] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_005.jpg — ao distance softer
- [5:33] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_006.jpg — scratch map texture
- [7:22] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_007.jpg — bevel difference mix setup
- [8:06] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_008.jpg — mix lighten chipping
- [9:13] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_009.jpg — chipping ramp contrast
- [10:38] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_010.jpg — noise texture settings
- [11:13] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_011.jpg — object texcoord mapping scale
- [11:53] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_012.jpg — noise mask on dust factor
- [13:40] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_013.jpg — mix multiply before lighten
- [14:36] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_014.jpg — darken brown edge result
- [16:30] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_015.jpg — base texture plugged
- [17:42] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_016.jpg — roughness colorramp
- [19:20] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_017.jpg — layer stack recap
- [20:20] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_018.jpg — labelled shader frames
- [21:12] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_019.jpg — ao mask edgewear
- [23:55] tutorials/frames/teaching-you-my-secret-shader-tricks---blender-3d-tutorial---t0048/frame_020.jpg — painterly mask on scratches

---

## Structured Notes

### Core Technique
A layered "Photoshop blend-mode" grime shader for hard-surface kitbash models: an image base colour, then an **Overlay** dust layer from Ambient Occlusion through a multi-stop Color Ramp, a **Darken** pass of brown "pre-wear", and a **Lighten** pass of chipped edges built from the bevel-difference trick, each layer masked by procedural noise for a painterly, airbrushed look.

### Summary
24m56s, single section, **Blender 5.3.0** (title bar in every frame, e.g. [frame_000]). Rendered in Cycles on GPU. This video demonstrates a technique: the full node graph is built step by step on a starship kitbash model (`Standard_Ship_Material`), and every layer is shown in the viewport as it goes in. The author treats Mix Color nodes as Photoshop layers. The stack, bottom to top [frame_018]: **Main Texture** → **Dust and Dirt** (Overlay) → **Pre Edge Wear Darkening** (Darken) → **Edge Wear** (Lighten) → Principled BSDF. Two "Painterly" noise masks break up the dust and the edge wear.

Two details are worth stealing on their own. First, a **blue colour stop placed just before white** in the AO ramp gives a faint cold tint at the dust falloff, which reads like weathering or sun damage [frame_004]. Second, the edge-wear mask is fed into a **second Ambient Occlusion node's Color input**, so wear disappears from crevices that would never get scuffed [frame_019] [frame_020]. The bevel-difference edge mask is credited on screen to Christopher Fraser and Riley B3D [transcript 6:44].

### Key Steps
1. **Base setup.** Start from a flat grey on a Principled BSDF (Metallic `0.328`, Roughness `0.500`, IOR `1.450`), with a **Bevel** node (Samples `8`, Radius `0.005`) in Normal to soften every edge. A **Hue/Saturation/Value** node (Hue `0.500`, Saturation `1.000`, Value `4.000`, Factor `1.000`) sits in front of Base Color as the adjustment layer for whatever texture comes later [frame_001].
2. **Dust source.** Add an **Ambient Occlusion** node: Samples `8`, **Inside off, Only Local off**. Both must be off, or separate unconnected kitbash parts will not occlude each other [frame_001] [transcript 1:38]. The starting Distance is `4.000` [frame_001].
3. AO output → a stretched-out **Color Ramp** (RGB, Linear) → a second **Hue/Saturation/Value** (Value `2.000`). That feeds the B input of a **Mix (Color)** node whose A is the base HSV; Clamp Factor is on and Factor is `0.500` [frame_002].
4. Add a **dusty orange/tan stop** in the middle of the AO ramp (position `0.565`). Then set the mix blend mode to **Overlay** from the Blending Mode menu (Mix / Darken / Multiply / Color Burn / Lighten / Screen / Color Dodge / Add / Overlay / Soft Light / Linear Light / Difference / …) [frame_003]. Overlay affects both darks and brights; Darken and Lighten only affect one side [transcript 3:14].
5. **The blue trick:** add a pale **blue stop just before the white end** of the AO ramp (4 stops; the blue stop sits at `0.860` in the frame), which tints the dust falloff [frame_004]. Raise the dust HSV Saturation to `2.000` [frame_004], then pull it back to `1.500` [frame_005].
6. Tune the AO **Distance** to the object's scale: small values give a sharp effect, large values a softer one. It is typed up to `10` here [frame_005], and the final graph uses `10.000` [frame_018]. The Overlay factor ends at `1.000` [frame_005].
7. **Edge-wear source map.** Load a grainy, soft scratch/noise image, `Scratches_04.png`, built by the author in Photoshop from free textures. It needs soft falloff as well as grain, because the hard edges are made in the shader [frame_006].
8. **Bevel-difference edge mask:** Texture Coordinate → **Mapping** (Point, Scale `1.000`) → `Scratches_04.png` (Linear, Flat, Repeat, Single Image, sRGB, Straight). Its **Color goes into the Radius socket** of a **Bevel** (Samples `8`). A second **Bevel** has Samples `2` and Radius `0.000`. Both Normals go into a **Mix (Color)** set to **Difference** (Clamp Factor on, Factor `1.000`), and the difference is the edge mask [frame_007].
9. Difference → **Color Ramp** → B of a new **Mix (Color)** set to **Lighten**, whose A is the Overlay result. Lighten → Base Color [frame_008]. Nothing shows at first because the base is too bright, so dim the core HSV (Value `4.000` → `2.000`) until the chips read [frame_008] [transcript 8:08].
10. Crush the edge ramp to taste (stop at `0.081` here) for white chipped edges on every corner [frame_009]. The final graph uses `0.681` [frame_000].
11. **Painterly dust mask:** a **Noise Texture** (3D, fBM, Normalize on) at Scale `15.000`, Detail `3.000`, Roughness `2.000`, with Lacunarity under edit [frame_010]. It settles at **Lacunarity `0.400`, Distortion `10.000`** [frame_011]. Noise → **Color Ramp** (stop at `0.307`) for contrast [frame_010].
12. Give it **Texture Coordinate ▸ Object** with a single reference object (`Cylinder.125`) so every part shares one mapping instead of per-object coordinates, via a **Mapping** node whose Scale is then edited [frame_011]. The final value is Scale `0.100` on all axes, in the "Dust Mask - Painterly" frame [frame_000].
13. Plug the painterly ramp into the **Overlay Factor**, so the dust comes through in swirly, airbrushed patches [frame_012].
14. **Pre-wear darkening:** insert a Mix (Color) between Overlay and Lighten, first as **Multiply** (Factor `1.000`) [frame_013]. Feed it a duplicate of the scratch/bevel-difference chain with an **inverted Color Ramp** (stop at `0.062`, brown) and switch it to **Darken**. Darken is more linear and easier to colour-pick than Multiply [frame_014] [transcript 14:33]. The bevel in this copy shows Radius `0.020` [frame_014].
15. Add a **Color Ramp between the scratch image and the Bevel** in the darkening chain (stop at `0.332`), so the dark band follows the scratches instead of spraying behind them [frame_015].
16. **Main texture:** plug in `Black_Dirty.jpg` → HSV (Value `2.000`) → the Overlay's A input. Its white scratches and brown runs echo the procedural layers [frame_015]. Scale the texture's mapping up to raise its apparent resolution relative to the effects [transcript 17:00].
17. **Roughness:** a **Color Ramp** (stop at `0.264`) driven from the layered colour → Principled **Roughness**, so worn metal is shinier than paint [frame_016].
18. Recap of the layer order: base texture, **Overlay** dust, **Darken** pre-scratch, **Lighten** chipping [frame_017] [transcript 19:10–20:14].
19. Organise it into labelled frames: **Edge Wear**, **Pre Edge Wear Darkening**, **Main Texture**, **Dust and Dirt**, **Dust Mask - Painterly**. Material Properties confirms Base Color ← Lighten, Roughness ← Color Ramp, Normal ← Bevel [frame_018].
20. **Keep wear out of crevices:** add a second **Ambient Occlusion** (Samples `8`, Distance `0.200`) → **Color Ramp** (stop at `0.622`), previewed straight to the surface to judge it [frame_019]. The edge-wear ramp output is wired into this AO node's **Color** input; AO → Color Ramp (`0.676`) then carries the masked wear on toward the Lighten layer [frame_020]. Exactly which Lighten socket receives it is `[unverified — wire end not legible]`.
21. **Painterly edge-wear mask:** copy the dust-mask noise chain (Mapping Scale `0.100`; Noise Scale `5.000`, Detail `3.000`, Roughness `1.000`, Lacunarity `0.400`, Distortion `10.000`; ramp stop at `0.455`) into the **Lighten Factor**, so some scratches fade out [frame_020]. In the final graph this frame is titled "Edge Wear Mask - Painterly", with Noise Scale `20.000` [frame_000].
22. Final graph, posted for screen-grabbing [frame_000]: Cycles, GPU Compute, viewport Noise Threshold `0.2000` / Max Samples `128`, render Noise Threshold `0.0050` / Max Samples `256`, OpenImageDenoise.

### Nodes / Settings
- **Principled BSDF**: Metallic 0.328, Roughness ← Color Ramp (0.264), IOR 1.450, Normal ← **Bevel** (Samples 8, Radius 0.005) [frame_001] [frame_016] [frame_018]
- **Main Texture**: `Black_Dirty.jpg` → Hue/Saturation/Value (0.500 / 1.000 / 2.000) [frame_015] [frame_000]
- **Dust and Dirt**: Ambient Occlusion (Samples 8, Inside off, Only Local off, Distance 10.000) → Color Ramp (black → tan → pale blue → white) → HSV (0.500 / 1.200 in final graph / 2.000) → Mix **Overlay** [frame_000] [frame_004] [frame_018]
- **Dust Mask - Painterly**: Texture Coordinate (Object) → Mapping (Scale 0.100) → Noise Texture (3D, fBM, Normalize, Scale 15.000, Detail 3.000, Roughness 2.000, Lacunarity 0.400, Distortion 10.000) → Color Ramp (0.243) → Overlay Factor [frame_000] [frame_011]
- **Edge Wear**: Texture Coordinate → Mapping (Point, Scale 1.000) → `Scratches_04.png` → Bevel.Radius (Samples 8); Bevel (Samples 2, Radius 0.000); Mix **Difference** (Factor 1.000) → Color Ramp (0.681) → AO.Color (Distance 0.200) → Color Ramp (0.676) → Mix **Lighten** [frame_007] [frame_020]
- **Pre Edge Wear Darkening**: same chain plus a Color Ramp (0.332 → 0.043 final) before the Bevel; inverted brown Color Ramp (0.062) → Mix **Darken** (Factor 1.000) [frame_014] [frame_015] [frame_000]
- **Edge Wear Mask - Painterly**: Mapping 0.100 → Noise (Scale 20.000, Detail 3.000, Roughness 1.000, Lacunarity 0.400, Distortion 10.000) → Color Ramp (0.455) → Lighten Factor [frame_000]
- Blend-mode logic: Overlay = dust (affects darks and brights), Darken = pre-scratch shadow, Lighten = chips [transcript 20:02–20:14]
- Render: Cycles, GPU Compute, OpenImageDenoise [frame_000]

### Difficulty
Intermediate. No single node is hard, but there are about 35 nodes across five layers, and the result depends on balancing many ramps by eye.

### Blender Version
Blender 5.3.0 (title bar, [frame_000]). Every node used (Ambient Occlusion, Bevel, Mix Color blend modes, Noise Texture) exists in Blender 3.x and 4.x, so the method is not version-locked.

### Tags
materials, shaders, procedural, cycles, intermediate, blender-5x

---

## Related Tutorials
- [3 Easy steps to make Realistic Materials](3-easy-steps-to-make-realistic-materials.md): the same bevel-difference edge-wear mask, used as a fully procedural paint-over-metal stack
- [How to texture REALISTIC buildings in Blender #b3d](how-to-texture-realistic-buildings-in-blender-b3d.md): procedural edge wear plus AO dirt as a finishing layer
- [Mastering Complex Textures in Blender](mastering-complex-textures-in-blender.md): layering procedural and scanned image textures
- [How To Make Better Materials In Blender 5.2](how-to-make-better-materials-in-blender-52.md): masking with Color Ramp and Noise Texture, and texture layering
