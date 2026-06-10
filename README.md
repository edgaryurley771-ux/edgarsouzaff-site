# edgarsouzaff-site
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Meu Site FF</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #0a0a0a;
    color: white;
    text-align: center;
}

header {
    padding: 20px;
}

.profile {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    object-fit: cover;
    border: 3px solid red;
}

h2 {
    margin: 10px 0;
}

.buttons button {
    background: #ff1e1e;
    color: white;
    border: none;
    padding: 10px 12px;
    margin: 5px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
}

.upload-area {
    margin-top: 15px;
    padding: 10px;
}

.upload-btn {
    background: white;
    color: black;
    border: none;
    padding: 10px 16px;
    border-radius: 10px;
    font-weight: bold;
    cursor: pointer;
}

.upload-btn:hover {
    opacity: 0.8;
}

#videos {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding-bottom: 40px;
}

.card {
    width: 92%;
    max-width: 450px;
    background: #141414;
    margin: 12px 0;
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid #222;
}

video {
    width: 100%;
}

.card-footer {
    display: flex;
    justify-content: space-between;
    padding: 8px;
}

.delete {
    background: #333;
    border: none;
    color: white;
    padding: 6px 10px;
    border-radius: 8px;
    cursor: pointer;
}
</style>
</head>

<body>

<header>
    <img class="profile" src="perfil.jpg" alt="Perfil">
    <h2>Meu Site FF</h2>

    <div class="buttons">
        <button onclick="window.open('https://youtube.com')">YouTube</button>
        <button onclick="window.open('https://instagram.com')">Instagram</button>
        <button onclick="window.open('https://tiktok.com')">TikTok</button>
    </div>

    <div class="upload-area">
        <h3>📤 Enviar vídeo</h3>
        <input type="file" id="upload" accept="video/*">
        <br><br>
        <button class="upload-btn" onclick="addVideo()">Upload</button>
    </div>
</header>

<hr style="border:1px solid #222">

<div id="videos"></div>

<script>
function addVideo() {
    const file = document.getElementById("upload").files[0];

    if (!file) {
        alert("Escolha um vídeo primeiro");
        return;
    }

    const url = URL.createObjectURL(file);

    let videos = JSON.parse(localStorage.getItem("videos") || "[]");
    videos.push(url);

    localStorage.setItem("videos", JSON.stringify(videos));

    loadVideos();
}

function deleteVideo(index) {
    let videos = JSON.parse(localStorage.getItem("videos") || "[]");
    videos.splice(index, 1);

    localStorage.setItem("videos", JSON.stringify(videos));

    loadVideos();
}

function loadVideos() {
    const container = document.getElementById("videos");
    container.innerHTML = "";

    let videos = JSON.parse(localStorage.getItem("videos") || "[]");

    videos.forEach((v, index) => {
        const card = document.createElement("div");
        card.className = "card";

        card.innerHTML = `
            <video src="${v}" controls></video>
            <div class="card-footer">
                <span>Seu vídeo</span>
                <button class="delete" onclick="deleteVideo(${index})">🗑</button>
            </div>
        `;

        container.appendChild(card);
    });
}

loadVideos();
</script>

</body>
</html>
