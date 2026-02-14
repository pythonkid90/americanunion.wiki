# POST /stats/map_upload
This endpoint uploads a new nation map to the servers to be displayed to users.

## Specific
This endpoint saves the image inputted under the key `new-colony-map` through c to `data/colony-map.png` to be displayed on the `/stats` route of the website. The image must be a .png file (MIME type `image/png`) in order for the request to succeed, or it will return a 415 response code. After the image is saved, the backend will also save a backup of the previous file, deleting the oldest backup still saved if there are already five backups, the maximum it will hold.

## Example
You can pass any `multipart/form-data` information as long as one key is `new-colony-map`. This can be done with a few lines of code, such as (from my frontend):
```javascript
document.querySelector("#map-upload").addEventListener('change', function (event) {
    const colonyMap = event.target.files[0];
    if (colonyMap && colonyMap.type === "image/png") {
        const colonyMapData = new FormData();
        colonyMapData.append('new-colony-map', colonyMap);

        fetch('/stats/map_upload', {
            method: 'POST',
            body: colonyMapData
        })
        .catch((error) => {
            console.error('Error:', error);
        });

        // Update image to a blob URL so that it will show the new image without reload.
        document.querySelector("#colony-map").src = URL.createObjectURL(colonyMap);
        document.querySelector("#map-download").href = URL.createObjectURL(colonyMap);
    }
});
```
Where `#map-upload` is:
```html
<input type="file" id="map-upload" accept="image/png" style="display: none;">
```