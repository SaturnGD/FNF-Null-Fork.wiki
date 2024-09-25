# Rendering Mode
So, for enabling rendering mode, ya gotta edit the script called "rendermode.lua" by finding the line that says

```local enabled = false -- enable it here```

and change false to true

Once you've done that, create a folder somewhere and name it anything you want, for this example it'll be called "RenderOutput" in my Videos folder.

When you've created the folder, open the rendermode.lua script and find the line that says

```local outputFile = "set output here" -- output file name```

and change the output file from "set output here" to where you'd put your videos and at the end of the directory link, add "\outputFile.mp4", it doesn't need to be called outputFile.mp4, but it HAS to end with .mp4

If ya struggle with getting rendering mode working, then I might have done something wrong or its broken.


# Audio (Optional)
If you want audio to be included, change

```local addAudio = false -- usually you want to have this be set to true```

to

```local addAudio = true -- usually you want to have this be set to true```

