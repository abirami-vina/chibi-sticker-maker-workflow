# Chibi Sticker Maker Walkthrough: Sheet Generation, Cropping, and Emote-Size Checks

*Use a chibi sticker maker to turn your OC into a sticker pack and animated chibi emotes. See our tested prompts, cropping steps, and emote-size checks.*

<img width="1280" height="720" alt="Ruby's original anime character alongside four chibi versions showing happy, sleepy, surprised, and annoyed expressions, created with PixAI's Chibi Sticker Maker." src="https://github.com/user-attachments/assets/12c51b7d-b86d-464d-85bb-cbaa524e12f8" />

*Turn your original character into a cute chibi sticker pack with PixAI's Chibi Sticker Maker.*

Ever scrolled through sticker pack after sticker pack, looking for something that feels right? We've all been there. Every pack is either generic or close to what we wanted but not quite there. Often, what we really want is a few reactions of our own, and all the better if they're acted out by a character we made.

So we took matters into our own hands. Our original character (OC), Ruby, has black curls, dark red eyes, and a red princess dress, and we ran her through the chibi sticker maker on PixAI. It's an AI chibi generator built into an anime-focused art platform: you upload your OC, and it turns it into a sheet of chibi-style stickers.

<img width="2230" height="1060" alt="Ruby's chibi sticker workflow: OC reference, sticker sheet, four cropped reactions, and two animated emotes." src="https://github.com/user-attachments/assets/9ba51179-0583-4879-a562-665326fb3621" />

*Going From OC to Chibi Stickers and Animated Emotes*

The result was a mini sticker pack of Ruby and two cute animated sticker GIFs.

<img width="980" height="480" alt="Two animated chibi emotes of Ruby: annoyed with crossed arms, and sleeping on a pillow." src="https://github.com/user-attachments/assets/3d584e7d-e3cf-44c1-a0ab-6e5dc812c0e1" />

*Ruby's Animated Chibi Emotes (Annoyed and Sleepy)*

The whole process was simple. You can generate a sticker sheet from your OC, pick four reactions with clearly different silhouettes, and crop them into individual stickers. Then animate the two whose motion reads fastest. We chose annoyed and sleepy, and used the cropped stickers as input instead of the original OC image, so the animated emotes match the static ones exactly.

Let's walk through how we did it with Ruby, including what went wrong along the way and how the emotes held up at actual size.

## Make an OC Sticker Pack with a Chibi Sticker Maker

We picked Ruby because her design is built from bold, high-contrast shapes, which comes in handy for small stickers. When a character shrinks to emote size, small details like lace trim or eye color are the first to fade. A dark mass of curls against a red dress stays readable, so Ruby is still recognizable when she's tiny and adorable.

We also gave her dark red eyes, and they helped more than we expected. Even shrunk down, they kept their color and didn't turn into black dots, so her face still had some life to it.

<img width="1104" height="1824" alt="Anime-style OC Ruby standing in a red princess dress with puffy sleeves, long black curly hair and dark red eyes, on a plain white background." src="https://github.com/user-attachments/assets/f2fed999-ae25-4b2a-ace5-1de3525e3c4c" />

*Ruby's Original OC Reference*

We will be using the image above as a reference to create the chibi sticker sheet. If you're choosing an OC to run through a chibi sticker maker, look for one strong feature, such as a hairstyle, a color, or an accessory that still reads at a glance.

### Generate a Chibi Sticker Sheet from Your OC

[PixAI's Chibi Sticker Generator](https://pixai.art/ai-tools/chibi-sticker) is a dedicated chibi sticker maker, so there's no prompt to write (unless you want to). We uploaded Ruby's reference image and clicked generate. What came back was one complete sticker sheet, with several chibi versions of Ruby on a single image, not a set of separate files.

The first sheet took a single attempt. Ruby appeared in a range of reactions, from laughing with her arms out to dozing on a pillow, and every sticker kept her black curls, dark red eyes, and red dress. The tool also added themed extras around her: roses, a strawberry cake, a teacup, old books, a hand mirror, and a white cat.

<img width="768" height="1280" alt="chibi sticker sheet of Ruby with black curly hair and a red dress in several expressions, surrounded by roses, cake, tea, books and a white cat." src="https://github.com/user-attachments/assets/f7721108-7528-4a5f-a574-85070b68e992" />

*Ruby's Chibi Sticker Sheet (First Attempt)*

This was a good sheet, but it didn’t have all the emotions that we wanted (an annoyed emotion of Ruby was missing). So, how do we include that? Luckily, the chibi sticker maker has an option to customize.

It opens the generation page with its built-in prompt. That prompt explains the layout. It asks for 8-10 chibi poses, miniature stickers taken from the OC's design, and decorations matched to the character's theme, all on a warm ivory background.

The expression list includes happy, sleeping, surprised, and shy, but not annoyed. That's why our first sheet had no annoyed, grumpy Ruby.

To fix that, we edited one line of the prompt, as shown below:

```text
“- 8–10 chibi character illustrations with different poses and expressions: happy, sleeping, surprised, annoyed (puffed cheeks, frowning, arms crossed), running, waving, shy, eating, playful, etc.”
```

And here’s the result we got.

<img width="768" height="1280" alt="Customized chibi sticker sheet of Ruby, now including an annoyed expression with crossed arms and puffed cheeks." src="https://github.com/user-attachments/assets/dee733c9-0cc5-448a-9b93-2d73bd437615" />

*New Sticker Sheet With Annoyed Ruby*

There she is, our grumpy, annoyed Ruby, on the first try. This is the sheet we'll use going forward.

### Pick Four Chibi Reactions That Read at Emote Size

Now that we had our sheet with the emotions that we wanted, we had to pick four emotions. From the sheet, we picked happy, sleepy, surprised, and annoyed.

Our rule was simple: if two reactions look alike when you squint, keep only one.

Here's what sets each one apart at a glance:

- **Happy:** arms flung wide.
- **Sleepy:** curled up on a pillow, with closed eyes and a "zzz."
- **Surprised:** both hands over her mouth.
- **Annoyed:** arms crossed, and cheeks puffed out.

Each one has its own silhouette, so you can tell them apart even before you see her face. We left out the other stickers. Some are sweet, but they didn't give us four clearly different shapes.

### Crop the Sheet into Transparent Sticker PNGs

Next, you can crop out the stickers you picked. The generator gives you one complete sheet rather than separate files, so we cropped each reaction out by hand in [Photopea](https://www.photopea.com/), a free online photo editor.

Here's how we cropped and cleaned up each sticker in Photopea:

1. Open the sheet from the **File** menu by clicking **Open**, or drag and drop it into Photopea.
2. Press **C** for the Crop tool and set the ratio to **1:1**. Drag a square around one reaction, leaving a little space around it, then press **Enter**.
3. Remove the ivory background by opening the **Select** menu and clicking **Remove BG**.
4. Clean up anything it missed with the **Magic Wand** and **Lasso** tools.
5. Export from the **File** menu by choosing **Export as**, then **PNG**, to keep the transparent background. Then undo the crop and repeat for the next reaction.

On the complete sheet, the reactions sit right next to roses, hearts, and other stickers, and a few of them even touch. That meant a straight crop always caught a bit of something else, so we removed those leftovers with the Lasso. The crop boxes also aren't all the same size, since each square is drawn to fit its own pose.

Here are the four reactions cropped out:

<img width="740" height="852" alt="Four cropped chibi stickers of Ruby labeled happy, sleepy, surprised, and annoyed." src="https://github.com/user-attachments/assets/c16e49d6-bc02-4e96-a876-61ba9ae531cb" />

*Ruby's Four Reactions, Cropped and Ready*

That's Ruby's static pack, done. If you have an OC of your own, you can [start a chibi sticker sheet on PixAI](https://eap.pixai.art/go/abirami) and pick your own four reactions the same way.

## Turn Two Reactions into Animated Chibi Emotes

With four clean stickers ready, it was time to bring a couple of them to life. We picked two to animate, but deciding which two took a bit of thought.

What helped was realizing that not every sticker needs to move. The best ones to animate are reactions where a small, repeatable motion makes the emotion clearer than a still image can.

That's why we went with annoyed and sleepy. The annoyed reaction already has crossed arms, puffed cheeks, and two huff clouds, so it's a grumpy "hmph" waiting to happen. In the sleepy one, Ruby is curled up on a pillow, so a bit of gentle breathing and a few floating Zs would be an easy motion to repeat. Both reactions show Ruby's mood at a glance, so even a short animation would get the feeling across right away.

To animate them, we used PixAI's [Chibi Animated Sticker Generator](https://pixai.art/ai-tools/gif-chibi-emote). Before starting, we had one question: would it accept a cropped sticker, or would it need the original OC image?

The cropped PNGs from Photopea uploaded without any issues, and Ruby looked the same in every loop, so we never needed the original OC image. Starting from the sticker also means the animated emotes match the static ones exactly.

### Animated Emote 1: Annoyed "Hmph" Head Turn

For the first loop, we uploaded the cropped annoyed sticker and started from the tool's ‘Cheers’ template. Cheers is a cheerful dance, though, and that doesn't suit a grumpy face. So we kept the template's structure and its rules for proportions and looping, and rewrote the movement.

In our version, Ruby keeps her arms crossed and turns away with a "hmph" as her huff clouds puff up, then turns back to glare. Her sticker shows no feet, so we skipped a foot stomp to stop the model from inventing them and gave her skirt a small bounce instead.

When you have the generator page opened, you can select custom and paste the following prompt after uploading the cropped image:

```text
“A cute, grumpy chibi "hmph" animation in a seamless loop.

Keep the character exactly as shown in the reference: the same chibi proportions, long black curly hair, dark red eyes, rosy cheeks, red off-shoulder dress with ruffled skirt, crossed arms, puffed cheeks, and the two small huff clouds beside her head. Do not redesign or re-proportion the character, and do not add an ahoge or any new hair strands.

The character sulks in a short, rhythmic loop:

She stands with her arms crossed firmly over her chest, cheeks puffed, eyebrows furrowed, and a small pouting frown, glaring forward.

She tilts and turns her head slightly to one side with her eyes closed, as if saying "hmph," while the two huff clouds puff out and grow a little bigger.

She turns her head back to the front, opens her eyes into an irritated glare, and the huff clouds shrink back to their original size.

Her dark red eyes stay clearly visible whenever they are open. Her arms stay crossed throughout the entire animation. Her long black curls sway gently with each head turn and settle back softly, without covering her face. Her ruffled skirt gives a slight bounce on each "hmph," then returns to its original shape.

Keep the motion small and snappy. Do not show or add feet, and do not move the character out of place. Keep the whole character and huff clouds centered and fully inside the frame.

The camera remains fixed and the background unchanged. Create a smooth, seamless loop with the final movement naturally connecting back to the beginning.”
```

The result was exactly the reaction we wanted. Ruby's "hmph" is small and snappy, and the loop restarts without a visible jump. Her curls, red eyes, and dress also stay the same from the first frame to the last. The tool exported it as a GIF, which we'll check in more detail later on.

<img width="960" height="960" alt="Animated chibi Ruby with crossed arms, turning her head away in a huff as small clouds puff beside her." src="https://github.com/user-attachments/assets/49bf286c-333c-4313-87b9-e18c61915bba" />

*Ruby's Annoyed "Hmph" Emote*

### Animated Emote 2: Sleepy Breathing Loop

For the second loop, we uploaded the cropped sleepy sticker and adapted the Cheers template the same way. This time we kept the motion small on purpose.

Ruby breathes slowly, nuzzles a little deeper into her pillow, and Zs drift up and fade. We locked her eyes closed, ruled out an ahoge again, and told the model not to lift her off the pillow, so the loop stays calm instead of turning into a dance.

Here's the full prompt:

```text
“A cute, cozy chibi sleeping animation in a seamless loop.

Keep the character exactly as shown in the reference: the same chibi proportions, long black curly hair, closed eyes, rosy cheeks, red dress with ruffled skirt, and the cream heart-shaped pillow with lace trim. Do not redesign or re-proportion the character, and do not add an ahoge or any new hair strands.

The character sleeps peacefully in a gentle, rhythmic loop:

She breathes slowly and softly, her shoulders and body rising and falling slightly with each breath.

She nuzzles her cheek a little deeper into the pillow with a small, content smile, then settles back.

Small "Z" letters float up from beside her head, drifting upward and fading out, with a new one appearing as the last one fades.

Her eyes stay closed throughout the entire animation. Her long black curls shift very slightly with each breath and settle back softly. The pillow gives a slight soft squish as she nuzzles, then returns to its original shape.

Keep the motion small, slow, and calm. Do not lift, roll, or move the character off the pillow. Keep the whole character and pillow centered and fully inside the frame.

The camera remains fixed and the background unchanged. Create a smooth, seamless loop with the final movement naturally connecting back to the beginning.”
```

And here's Ruby, fast asleep:

<img width="960" height="960" alt="Animated chibi Ruby asleep on a heart-shaped pillow, breathing gently as small Z letters float up." src="https://github.com/user-attachments/assets/b9cc6843-8454-48f4-8f86-3ca36ee51581" />

*Ruby's Sleepy Emote*

The output GIF was calm and clear. The breathing is gentle, the floating Zs make the mood obvious, and it still reads well as a tiny emote.

### What Went Wrong with the Unedited Template

Before writing our own prompts, we tested the Cheers template as-is on the cropped happy sticker, and it gave us a dancing GIF.

The dance itself looked great. It was bouncy, smooth, and still clearly Ruby. But one detail didn't belong. She came out with an ahoge, a single upright strand of hair she's never had. The template specifically asks for a bouncing ahoge, so the model added one even though Ruby's design doesn't include it.

The background was the other surprise. Even though the happy sticker we uploaded was transparent, the GIF came back on solid black.

<img width="960" height="960" alt="Animated chibi Ruby dancing on a solid black background, with an upright ahoge strand added to her hair." src="https://github.com/user-attachments/assets/3928743c-ff95-4bb8-9cd9-58a8636e7212" />

*Ruby Cheering With Ahoge and Black Background*

That's why we edited the template for the final loops instead of using it as-is. We removed the ahoge line, added "do not add an ahoge or any new hair strands," and described how her curls should move instead.

Both final loops, annoyed and sleepy, also kept their transparent backgrounds. We’ll cover how to check your own files in the next section, and PixAI's [guide to making animated chibi emotes](https://blog.pixai.art/en/animated-chibi-emotes/) goes deeper into exporting and checking your loops.

## Check Your Chibi Emotes at Actual Size

A loop that looks great at full size can fall apart once it shrinks to emote size, so we checked both at 128 px and 64 px. We checked four things: whether her face stayed readable, whether her black curls and red dress were still recognizable, whether she stayed inside the frame while moving, and whether the last frame flowed back into the first without a jump.

At 128 px, both loops looked fine. Ruby was easy to recognize, and the annoyed and sleepy moods came through right away. At 64 px, some details were still noticeable, though not clearly. Her curls and red dress held up as shapes, while the finer details softened.

Neither loop had a visible jump where it restarts. Ruby also stayed fully inside the frame in both loops, even at the widest point of the head turn and the pillow nuzzle, so nothing gets clipped at the edges.

To run the same check on your own emotes, you can use the free [Ezgif](https://ezgif.com) resize tool to shrink the GIF and watch it play at the new size.

<img width="470" height="410" alt="Ruby's annoyed and sleepy chibi emotes shown at 128 and 64 pixels." src="https://github.com/user-attachments/assets/823a2df4-e017-4ff1-b9b1-59774b1bd5fe" />

*Ruby's Emotes at 128 px and 64 px*

### Check Transparency on Light and Dark Backgrounds

Our input cropped stickers were transparent PNGs, and both final loops came back transparent too (the backgrounds). That isn't guaranteed, though. Our Cheers test of happy Ruby came back on solid black, even though the sticker we uploaded was transparent (even though the template prompt mentioned to leave the background ‘unchanged’). So check every file you download before you share it.

Both final loops (annoyed and sleepy) sit cleanly on dark and light backgrounds. There's no box around Ruby, and her curls, the pillow's lace edge, and the huff clouds all keep their shape against black and white.

<img width="1018" height="938" alt="Ruby's transparent annoyed and sleepy emotes shown on a black background and a white background." src="https://github.com/user-attachments/assets/00f51cd3-5d50-4806-9d23-ccd117670ac1" />

*Transparent on Light and Dark*

## Animated Chibi Emote File Details: Format, Size, and Transparency

Before uploading the emotes anywhere, like a chat app or a stream, we noted the basics for each loop, including what went in, how it moves, and what came out.

Both exports came out in the same format and at the same dimensions, so the main difference is file size. The sleepy one is almost a megabyte heavier, most likely because of all the detail in the pillow and its lace trim.

<img width="1280" height="720" alt="Table comparing Ruby's annoyed and sleepy GIF emotes: both 960×960 with clean transparent backgrounds, at 2.07 MB and 2.95 MB." src="https://github.com/user-attachments/assets/427b7e17-b7d5-40a8-9459-31e0a88aa2e5" />

*Ruby's Emote File Check*

## FAQs: Chibi Stickers and Animated Emotes

If you're about to try this with your own OC, a few questions are likely to come up. Here are the ones we had along the way, answered from what we found while making Ruby's pack.

### Can I animate a sticker I made from my OC?

Yes, you can animate a sticker you made from your OC. We uploaded our cropped stickers to the Chibi Animated Sticker Generator with no issues, and Ruby looked the same in every loop. We never needed the original OC image.

### Do I need to crop a sticker sheet into individual images?

Yes, you'll need to crop each sticker out of the sheet. The chibi sticker maker gives you one complete sheet, so every sticker has to be cut out before you can use or animate it. We cropped ours in Photopea and then removed the background to get transparent PNGs.

### How can I tell whether an animated emote loops cleanly and has a transparent background?

The easiest way to check the loop is to watch the moment the animation restarts. A clean loop has no visible jump between the last frame and the first. To check transparency, view the downloaded file on both a black and a white background. If a box shows up on either one, the background isn't transparent.

## Wrapping Up Ruby's OC Sticker Pack

One OC, four reactions, two loops, and every piece still looks like Ruby. The biggest lesson for us was that a good emote comes from choosing well more than from adding detail.

Reactions with distinct silhouettes stayed readable at 64 px, and the two we animated worked because their motion was small and obvious. Starting from the cropped stickers also kept the animated emotes matching the static ones. It's a small OC sticker pack, but it's one we'll actually use, and yours could be next.

If you don't have a PixAI account yet, you can sign up through [our invite link](https://pixai.art/referral?refCode=QCZS8EZS&utm_source=referral&ref_entry=bonus_quest&ref_platform=web&share_copy_id=SC-EN-LINK-T4). Register through the link, verify your email if you sign up by email, claim the Daily Reward on two separate days, and make at least one image or video. Once you qualify, you'll get 50,000 credits within 24 hours, and so will we. [PixAI's referral guide](https://blog.pixai.art/en/pixai-referral-program/) has the full details.
