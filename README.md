# Dibrugarh-University-Story
Story Uploading
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Dibrugarh University Story - Upload and share your Dibrugarh University memories with photos and links.">
    <meta name="keywords" content="Dibrugarh University, Photo Upload, Memories, Links">
    <meta name="author" content="Your Name">
    <title>Dibrugarh University Story</title>
    <style>
        body { font-family: Arial, sans-serif; background: #f0f2f5; margin: 0; padding: 0;}
        header { background: #004080; color: white; text-align: center; padding: 20px; }
        h1 { margin: 0; }
        .upload-form { text-align: center; margin: 20px; }
        input, button { padding: 10px; margin: 5px; }
        .gallery { display: flex; flex-wrap: wrap; justify-content: center; gap: 20px; margin: 20px; }
        .card { border: 1px solid #ccc; padding: 10px; background: white; border-radius: 10px; text-align: center; width: 200px;}
        .card img { max-width: 100%; border-radius: 10px; }
    </style>
</head>
<body>
    <header>
        <h1>Dibrugarh University Story</h1>
    </header>

    <div class="upload-form">
        <input type="text" id="link" placeholder="Enter URL" />
        <input type="file" id="image" accept="image/*" />
        <button onclick="uploadPhoto()">Upload</button>
    </div>

    <div class="gallery" id="gallery"></div>

    <script>
        function uploadPhoto() {
            const fileInput = document.getElementById('image');
            const linkInput = document.getElementById('link').value;

            if(fileInput.files.length === 0 || linkInput === '') {
                alert('Please choose an image and enter a link.');
                return;
            }

            const file = fileInput.files[0];
            const reader = new FileReader();

            reader.onload = function(e) {
                const gallery = document.getElementById('gallery');
                const card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `<a href="${linkInput}" target="_blank"><img src="${e.target.result}" alt="Photo"></a>`;
                gallery.appendChild(card);
            }
            reader.readAsDataURL(file);

            // Clear inputs
            fileInput.value = '';
            document.getElementById('link').value = '';
        }
    </script>
</body>
</html>
