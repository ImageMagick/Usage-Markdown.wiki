# Markdown Definitions for ImageGeneration
Overview of Markdown CodeBlock attributes for managing the behavior of image generation scripts.

## Skip CodeBlocks

Any block of code containing a `skip` CSS classname will be omitted from image generation script.

    ~~~{.skip}
    Codeblock not to be executed
    ~~~

## Hidden CodeBlocks

Many documents require additional embedded commands to be run, however, they are not directly related to the topic of the document/example. The common `hide` classname is inherited by many CSS frameworks, and will not displayed in browser.

    ~~~{.hide}
    # Create a browser view able version of output MVG example
    convert example.mvg example.mvg.gif
    ~~~

## Capturing Output

Both _stderr_ and _stdout_ can be captured. The expected handling of captured output is to redirect the stream to a text file, and generate a GIF image displaying the content of.

    ~~~{data-capture-out="example_stdout.txt"}
    identify -verbose rose:
    ~~~
    [![](example_stdout.txt.gif)](example.stdout.txt)

Use `data-capture-err="file.txt"` to capture _stderr_
