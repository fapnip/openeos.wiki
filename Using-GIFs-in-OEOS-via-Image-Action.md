The EOS editor on milovana.com only supports uploading JPEG images and MP3 files.   

To use GIF, WEBP, or any other image format, you'll need to upload them to https://imgbb.com/ and then link them by hand in EOS.

To create a link to a non JPEG in EOS:

1. Upload a simple placeholder.jpg to EOS' file area. Can be an image of anything and named anything.

2. Now, add an Image action to your tease and select that placeholder.jpg file.

3. [URL encode](https://meyerweb.com/eric/tools/dencoder/) the link to your imgbb.com image.   

   For example:

   `https://i.ibb.co/9tCcvRq/cindymello-029.jpg`

   Becomes:

   `https%3A%2F%2Fi.ibb.co%2F9tCcvRq%2Fcindymello-029.jpg`

4. Append that link to the file:placeholder.jpg locator in your Image action, along with some special sauce.

   The locator should now look like:

   `file:placeholder.jpg+(|oeos:https%3A%2F%2Fi.ibb.co%2F9tCcvRq%2Fcindymello-029.jpg)`

   Note that the URL encoded link is wrapped by `+(|oeos:` and `)`

If you'd like to create a list of image links that OEOS will randomly select from, you need to put the links in a JSON array, then URL encode that.:

For example:

`["https://i.ibb.co/RpCr1NW/3qzl-s.jpg","https%3A%2F%2Fi.ibb.co%2F9tCcvRq%2Fcindymello-029.jpg"]`

Would become:

`%5B%22https%3A%2F%2Fi.ibb.co%2FRpCr1NW%2F3qzl-s.jpg%22%2C%22https%253A%252F%252Fi.ibb.co%252F9tCcvRq%252Fcindymello-029.jpg%22%5D`

And then finally:

`file:placeholder.jpg+(|oeos:%5B%22https%3A%2F%2Fi.ibb.co%2FRpCr1NW%2F3qzl-s.jpg%22%2C%22https%253A%252F%252Fi.ibb.co%252F9tCcvRq%252Fcindymello-029.jpg%22%5D)`
      