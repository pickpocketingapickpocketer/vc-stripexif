# stripexif

a vencord plugin that quietly scrubs the metadata out of your images before they ever leave your machine.

every photo you take has a bunch of stuff baked into it that you probably don't think about. where you were standing, what phone you have, when you took it, sometimes your name if you've ever touched the file with photoshop. discord serves uploaded attachments as-is, so whoever downloads your image gets all of that for free.

this plugin sits between you and the upload button and removes it. locally, before anything is sent anywhere.

## what it catches

works on jpeg and png, through every way you can get a file into discord:

- the file picker
- drag and drop
- pasting from clipboard

it removes exif (including gps), xmp, iptc, photoshop blobs, text chunks, timestamps and comments. it also trims any leftover data hiding after the end of the image, which some cropping tools are known to leave behind.

color profiles stay. the actual image data is never touched or re-encoded, so quality is exactly what it was. byte for byte the pixels are the same, the file is just a little smaller and a lot quieter.

if a file claims to be an image but doesn't parse as one, it gets uploaded unmodified and you get a warning toast instead of a silent failure.

## install

you need a vencord install [built from source](https://docs.vencord.dev/installing/), userplugins don't work with the regular installer build. then:

```sh
cd Vencord/src/userplugins
git clone https://github.com/pickpocketingapickpocketer/vc-stripexif stripExif
cd ../..
pnpm build
```

restart discord, then enable **StripExif** in settings → plugins.

## settings

there's one. a toast that tells you when metadata got removed from an upload. it's on by default so you can see it actually doing something, turn it off once you trust it.

## checking it works

upload a photo from your phone somewhere, download it back, and run it through [exiftool](https://exiftool.org/). you should see image dimensions and not much else.

## notes

- only jpeg and png for now. webp and video are untouched, so maybe think twice before posting those if location matters to you
- this does nothing about what's *in* the picture. street signs are still street signs
- filenames are also a thing. pairs nicely with the built in anonymise file names plugin

## license

[gpl 3.0](LICENSE), same as vencord.
