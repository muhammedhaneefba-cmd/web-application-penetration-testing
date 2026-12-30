# File Upload Testing Checklist

Notes I use when a web app allows file uploads.
I only test on systems where I have permission.

## First checks
- Note which file types the app says it accepts.
- Note the size limit shown in the app.
- Upload a normal allowed file. Confirm it works.
- Check where the uploaded file can be opened from.
- Check if the file name stays the same or changes.

## File type checks
- Try a file with a double extension, like test.php.jpg.
- Try an uppercase extension, like test.JPG.
- Try changing only the content type in Burp.
- Try a file with no extension.
- Try a very long file name.
- Try special characters in the file name.

## Access checks
- Open the uploaded file without login. See if it loads.
- Upload as one user. Try to open it as another user.
- Guess or change the file ID in the URL. Check the response.
- Check if old uploaded files are removed after delete.

## Content checks
- Upload an image with extra text inside it.
- Check if the app strips metadata from images.
- Upload a zip file if allowed. Check what gets extracted.
- Check for error messages that reveal server paths.

## What to record
- Request and response for each test.
- Exact file name and type used.
- Whether the file was stored, renamed, or rejected.
- Impact in simple words. Who can access the file and why it matters.
