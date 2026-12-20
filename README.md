<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="All songs in one web. Upload your own MP3 and WAV files, create playlists, add YouTube links, and enjoy a live audio visualizer.">
<title>All Songs in One Web · Your Music. Your Mood. Your World.</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;600&family=Manrope:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #05060a;
    --panel: #0b0d13;
    --line: #1b1f2b;
    --text: #e8ecf5;
    --muted: #6f7890;
    --cyan: #3ef0ff;
    --magenta: #ff3d9a;
    --violet: #8b5cff;
    --bass: 0;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  button, input, select { font: inherit; color: inherit; }
  button { background: none; border: 0; cursor: pointer; }
  :focus-visible { outline: 2px solid var(--cyan); outline-offset: 2px; }
  body {
    background: var(--bg);
    color: var(--text);
    font: 15px/1.5 "Manrope", system-ui, sans-serif;
    min-height: 100vh;
    padding-bottom: 112px;
  }

  /* Layout */
  .app { display: grid; grid-template-columns: minmax(0, 1fr) 340px; min-height: 100vh; }
  .main { display: flex; flex-direction: column; min-width: 0; }

  /* Stage + visualizer */
  .stage {
    position: relative;
    height: 52vh;
    min-height: 300px;
    overflow: hidden;
    isolation: isolate;
    border-bottom: 1px solid var(--line);
  }
  .stage::before {
    content: "";
    position: absolute;
    inset: -30%;
    z-index: -1;
    background: radial-gradient(closest-side, rgba(139, 92, 255, .45), transparent);
    opacity: calc(.2 + var(--bass) * 1.4);
    transform: scale(calc(1 + var(--bass) * .3));
    pointer-events: none;
  }
  .stage.drag { outline: 1px dashed var(--cyan); outline-offset: -12px; }
  #viz { position: absolute; inset: 0; width: 100%; height: 100%; }
  .now {
    position: absolute; left: 0; right: 0; bottom: 0;
    padding: 32px; max-width: 760px; z-index: 1;
  }
  .title {
    font: 600 clamp(1.4rem, 3.2vw, 2.6rem)/1.15 "Unbounded", sans-serif;
    letter-spacing: -.01em;
    overflow-wrap: anywhere;
    text-shadow: 0 0 calc(6px + var(--bass) * 36px) rgba(62, 240, 255, .55);
  }
  .sub { color: var(--muted); margin-top: 8px; }

  /* YouTube embed */
  .yt { display: none; padding: 20px 32px 0; }
  .yt iframe {
    display: block; width: 100%; max-width: 880px; aspect-ratio: 16 / 9;
    border: 0; border-radius: 12px; background: #000;
  }

  /* Intake */
  .intake { display: flex; flex-wrap: wrap; gap: 12px; padding: 20px 32px; align-items: center; }
  .btn {
    padding: 10px 16px; border: 1px solid var(--line); border-radius: 10px;
    background: var(--panel); transition: border-color .2s, color .2s;
  }
  .btn:hover { border-color: var(--cyan); color: var(--cyan); }
  .yt-form { display: flex; gap: 8px; flex: 1; min-width: 260px; flex-wrap: wrap; }
  .yt-form input {
    flex: 1; min-width: 0; background: var(--panel); border: 1px solid var(--line);
    border-radius: 10px; padding: 10px 14px;
  }
  .yt-form input:focus { outline: none; border-color: var(--magenta); }
  .msg { color: var(--magenta); font-size: .9em; width: 100%; min-height: 1.2em; }

  /* Playlist sidebar */
  .side {
    border-left: 1px solid var(--line); background: var(--panel);
    display: flex; flex-direction: column; min-height: 0;
  }
  .side-head { display: flex; gap: 8px; padding: 16px; border-bottom: 1px solid var(--line); }
  .side select {
    flex: 1; min-width: 0; background: var(--bg); border: 1px solid var(--line);
    border-radius: 8px; padding: 8px 10px;
  }
  .side .btn { padding: 8px 12px; }
  .tracks { list-style: none; overflow: auto; flex: 1; padding: 8px; }
  .track { display: flex; align-items: center; border-radius: 10px; }
  .track:hover { background: rgba(255, 255, 255, .03); }
  .t-play {
    flex: 1; min-width: 0; display: flex; align-items: center; gap: 12px;
    padding: 10px; text-align: left;
  }
  .idx { width: 22px; color: var(--muted); text-align: center; font-variant-numeric: tabular-nums; }
  .t-name { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .track.on .t-name { color: var(--cyan); }
  .track.on .idx { color: var(--magenta); }
  .badge { font-size: .72rem; color: var(--muted); border: 1px solid var(--line); border-radius: 999px; padding: 1px 8px; }
  .t-del { color: var(--muted); font-size: 1.2rem; padding: 6px 10px; border-radius: 8px; }
  .t-del:hover { color: var(--magenta); }
  .empty { display: none; color: var(--muted); padding: 28px 24px; line-height: 1.6; overflow: auto; }
  .empty h2 { font: 600 1.05rem/1.3 "Unbounded", sans-serif; color: var(--text); margin-bottom: 10px; }
  .empty p + p { margin-top: 12px; }
  .empty ul { list-style: none; margin: 16px 0; display: grid; gap: 8px; }
  .empty li { color: var(--text); }
  .empty li::before {
    content: ""; display: inline-block; width: 6px; height: 6px; margin-right: 10px;
    border-radius: 50%; background: var(--cyan); box-shadow: 0 0 8px var(--cyan); vertical-align: middle;
  }
  .empty .tagline { color: var(--magenta); }

  /* Player bar */
  .player {
    position: fixed; left: 0; right: 0; bottom: 0; z-index: 10;
    display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 2fr) minmax(0, 1fr);
    gap: 24px; align-items: center; padding: 14px 24px;
    background: rgba(11, 13, 19, .9); backdrop-filter: blur(14px);
    border-top: 1px solid var(--line);
  }
  .np { min-width: 0; }
  .np-title { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .np-sub { color: var(--muted); font-size: .85rem; }
  .ctrls { display: flex; flex-direction: column; align-items: center; gap: 8px; width: 100%; }
  .btns { display: flex; align-items: center; gap: 10px; }
  .icon {
    width: 40px; height: 40px; display: grid; place-items: center;
    border-radius: 50%; color: var(--text); transition: color .2s;
  }
  .icon:hover { color: var(--cyan); }
  .icon.toggle { width: auto; padding: 0 8px; font-size: .8rem; color: var(--muted); }
  .icon.toggle.on { color: var(--cyan); }
  .play {
    width: 52px; height: 52px; color: #fff;
    background: linear-gradient(135deg, var(--magenta), var(--violet));
    box-shadow: 0 0 24px rgba(255, 61, 154, .45);
    transition: box-shadow .25s, transform .15s;
  }
  .play:hover { color: #fff; box-shadow: 0 0 34px rgba(255, 61, 154, .7); }
  .play:active { transform: scale(.96); }
  .seek {
    display: flex; align-items: center; gap: 10px; width: 100%;
    font-size: .8rem; color: var(--muted); font-variant-numeric: tabular-nums;
  }
  input[type="range"] {
    -webkit-appearance: none; appearance: none; flex: 1; min-width: 0;
    height: 4px; border-radius: 4px; background: var(--line); cursor: pointer;
  }
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none; width: 12px; height: 12px; border-radius: 50%;
    background: var(--cyan); box-shadow: 0 0 10px var(--cyan);
  }
  input[type="range"]::-moz-range-thumb {
    width: 12px; height: 12px; border: 0; border-radius: 50%;
    background: var(--cyan); box-shadow: 0 0 10px var(--cyan);
  }
  input[type="range"]:disabled { opacity: .35; cursor: default; }
  .vol { justify-self: end; width: 100%; max-width: 200px; }

  .side-tools { display: flex; gap: 8px; padding: 12px 16px; border-bottom: 1px solid var(--line); }
  .side-tools input {
    flex: 1; min-width: 0; background: var(--bg); border: 1px solid var(--line);
    border-radius: 8px; padding: 8px 10px;
  }
  .side-tools input:focus { outline: none; border-color: var(--cyan); }
  .side-tools .btn { padding: 8px 12px; white-space: nowrap; }
  .side-tools .btn.on { border-color: var(--magenta); color: var(--magenta); }
  .t-meta { flex: 1; min-width: 0; display: flex; flex-direction: column; }
  .t-meta .t-name { flex: none; }
  .t-artist { color: var(--muted); font-size: .82rem; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .fav { color: var(--muted); font-size: 1rem; padding: 6px 8px; border-radius: 8px; }
  .fav:hover { color: var(--magenta); }
  .fav.on { color: var(--magenta); }
  .nomatch { color: var(--muted); padding: 16px; list-style: none; }

  /* Responsive */
  @media (max-width: 820px) {
    .app { grid-template-columns: 1fr; }
    .side { border-left: 0; border-top: 1px solid var(--line); }
    .stage { height: 40vh; min-height: 260px; }
    .now, .intake, .yt { padding-left: 20px; padding-right: 20px; }
    .player { grid-template-columns: 1fr; gap: 12px; padding: 12px 16px; }
    .vol { display: none; }
    body { padding-bottom: 170px; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before { transition: none !important; }
  }
</style>
</head>
<body>
<div class="app">
  <main class="main">
    <section class="stage" id="stage">
      <canvas id="viz" aria-hidden="true"></canvas>
      <div class="now">
        <h1 class="title" id="title">Your Music. Your Mood. Your World.</h1>
        <p class="sub" id="sub">Press Play and Feel the Music!</p>
      </div>
    </section>

    <div class="yt" id="ytWrap">
      <iframe id="ytFrame" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen title="YouTube player"></iframe>
    </div>

    <section class="intake">
      <label class="btn" for="fileInput">Add audio files</label>
      <input type="file" id="fileInput" accept=".mp3,.wav,audio/mpeg,audio/wav" multiple hidden>
      <form class="yt-form" id="ytForm">
        <input id="ytUrl" type="text" inputmode="url" placeholder="Paste a YouTube link" aria-label="YouTube link">
        <button class="btn" type="submit">Add link</button>
        <p class="msg" id="msg" role="status"></p>
      </form>
    </section>
  </main>

  <aside class="side">
    <div class="side-head">
      <select id="listSelect" aria-label="Playlist"></select>
      <button class="btn" id="newList" type="button">New</button>
      <button class="btn" id="delList" type="button">Delete</button>
    </div>
    <div class="side-tools">
      <input type="search" id="search" placeholder="Search songs" aria-label="Search songs">
      <button class="btn" id="favFilter" type="button">♥ Favorites</button>
    </div>
    <ol class="tracks" id="tracks"></ol>
    <div class="empty" id="empty">
      <h2>All songs in one web</h2>
      <p>Enjoy all your favorite music in one place. Upload your MP3 and WAV files, create playlists, organize your songs, and enjoy a beautiful music experience.</p>
      <ul>
        <li>Play all your favorite songs</li>
        <li>Upload MP3 and WAV files</li>
        <li>Create your own playlists</li>
        <li>Control volume and playback</li>
        <li>Enjoy a live audio visualizer</li>
        <li>Modern minimalist dark-mode design</li>
        <li>Add YouTube music links</li>
      </ul>
      <p>Add audio files above, or drop them anywhere on the page.</p>
      <p class="tagline">One website. All your music. Endless vibes.</p>
    </div>
  </aside>
</div>

<footer class="player">
  <div class="np">
    <div class="np-title" id="npTitle">Nothing playing</div>
    <div class="np-sub" id="npSub">Select a track to start</div>
  </div>

  <div class="ctrls">
    <div class="btns">
      <button class="icon toggle" id="shuffleBtn" type="button" aria-pressed="false">Shuffle</button>
      <button class="icon" id="prevBtn" type="button" aria-label="Previous track">
        <svg viewBox="0 0 24 24" width="22" height="22"><path d="M6 6h2v12H6zM9.5 12L18 6v12z" fill="currentColor"/></svg>
      </button>
      <button class="icon play" id="playBtn" type="button" aria-label="Play">
        <svg viewBox="0 0 24 24" width="24" height="24"><path d="M8 5v14l11-7z" fill="currentColor"/></svg>
      </button>
      <button class="icon" id="nextBtn" type="button" aria-label="Next track">
        <svg viewBox="0 0 24 24" width="22" height="22"><path d="M16 6h2v12h-2zM6 6l8.5 6L6 18z" fill="currentColor"/></svg>
      </button>
      <button class="icon toggle" id="repeatBtn" type="button" aria-pressed="false">Repeat</button>
    </div>
    <div class="seek">
      <span id="cur">0:00</span>
      <input type="range" id="seek" min="0" max="1000" value="0" aria-label="Seek" disabled>
      <span id="dur">0:00</span>
    </div>
  </div>

  <div class="vol">
    <input type="range" id="vol" min="0" max="1" step="0.01" value="0.8" aria-label="Volume">
  </div>
</footer>

<script>
(() => {
  const $ = (s) => document.querySelector(s);
  const uid = () => Math.random().toString(36).slice(2, 9);
  const esc = (s) => s.replace(/[&<>"']/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
  const fmt = (s) => (isFinite(s) ? `${Math.floor(s / 60)}:${String(Math.floor(s % 60)).padStart(2, "0")}` : "0:00");
  const ICON_PLAY = '<svg viewBox="0 0 24 24" width="24" height="24"><path d="M8 5v14l11-7z" fill="currentColor"/></svg>';
  const ICON_PAUSE = '<svg viewBox="0 0 24 24" width="24" height="24"><path d="M6 5h4v14H6zM14 5h4v14h-4z" fill="currentColor"/></svg>';

  // ---------- State ----------
  const state = {
    lists: [{ id: uid(), name: "Library", tracks: [] }],
    activeId: null,
    play: { listId: null, index: -1 },
    playing: false,
    mode: "local",          // "local" (audio element) or "yt" (embed)
    shuffle: false,
    repeat: false,
    query: "",
    onlyFavs: false,
  };
  state.activeId = state.lists[0].id;

  const activeList = () => state.lists.find((l) => l.id === state.activeId);
  const playList = () => state.lists.find((l) => l.id === state.play.listId);
  const nowTrack = () => (playList() && playList().tracks[state.play.index]) || null;

  // ---------- Audio + Web Audio graph ----------
  const audio = new Audio();
  audio.preload = "auto";
  audio.volume = 0.8;

  let actx = null, analyser = null, freqData = null, timeData = null;

  // Created on the first user gesture, because browsers require one to start audio.
  function ensureGraph() {
    if (actx) {
      if (actx.state === "suspended") actx.resume();
      return;
    }
    actx = new (window.AudioContext || window.webkitAudioContext)();
    const source = actx.createMediaElementSource(audio);
    analyser = actx.createAnalyser();
    analyser.fftSize = 2048;
    analyser.smoothingTimeConstant = 0.8;
    source.connect(analyser);
    analyser.connect(actx.destination);
    freqData = new Uint8Array(analyser.frequencyBinCount);
    timeData = new Uint8Array(analyser.fftSize);
  }

  audio.addEventListener("play", () => { if (state.mode === "local") { state.playing = true; render(); } });
  audio.addEventListener("pause", () => { if (state.mode === "local") { state.playing = false; render(); } });
  audio.addEventListener("ended", () => step(1));
  audio.addEventListener("loadedmetadata", () => { $("#dur").textContent = fmt(audio.duration); });
  audio.addEventListener("timeupdate", () => {
    if (state.mode !== "local") return;
    $("#cur").textContent = fmt(audio.currentTime);
    if (!seekDragging && audio.duration) $("#seek").value = (audio.currentTime / audio.duration) * 1000;
  });

  // ---------- YouTube embed control (postMessage API) ----------
  function ytCmd(func) {
    $("#ytFrame").contentWindow?.postMessage(JSON.stringify({ event: "command", func, args: [] }), "*");
  }

  // ---------- Playback ----------
  function setMode(mode) {
    state.mode = mode;
    const isYt = mode === "yt";
    $("#ytWrap").style.display = isYt ? "block" : "none";
    $("#seek").disabled = isYt;
    if (!isYt) $("#ytFrame").src = "about:blank";
  }

  function stopAll() {
    audio.pause();
    setMode("local");
    $("#ytFrame").src = "about:blank";
    state.play = { listId: null, index: -1 };
    state.playing = false;
    $("#cur").textContent = "0:00";
    $("#dur").textContent = "0:00";
    $("#seek").value = 0;
  }

  async function playAt(listId, index) {
    const list = state.lists.find((l) => l.id === listId);
    const t = list && list.tracks[index];
    if (!t) return;
    state.play = { listId, index };
    ensureGraph();

    if (t.type === "yt") {
      audio.pause();                       // set mode first so the async pause event is ignored
      setMode("yt");
      $("#ytFrame").src = `https://www.youtube.com/embed/${t.ytId}?enablejsapi=1&autoplay=1&rel=0`;
      state.playing = true;
    } else {
      setMode("local");
      audio.src = t.url;
      try {
        await audio.play();
      } catch (err) {
        state.playing = false;
        showMsg("The browser blocked playback. Press Play again.");
        console.error(err);
      }
    }
    render();
  }

  function togglePlay() {
    const t = nowTrack();
    if (!t) {
      const l = activeList();
      if (l.tracks.length) playAt(l.id, 0);
      return;
    }
    if (state.mode === "yt") {
      ytCmd(state.playing ? "pauseVideo" : "playVideo");
      state.playing = !state.playing;
      render();
    } else if (audio.paused) {
      ensureGraph();
      audio.play();
    } else {
      audio.pause();
    }
  }

  function step(dir) {
    const l = playList();
    if (!l || !l.tracks.length) return;
    let i;
    if (state.shuffle && l.tracks.length > 1) {
      do { i = Math.floor(Math.random() * l.tracks.length); } while (i === state.play.index);
    } else {
      i = state.play.index + dir;
      if (i >= l.tracks.length) {
        if (!state.repeat) { audio.pause(); state.playing = false; render(); return; }
        i = 0;
      }
      if (i < 0) i = l.tracks.length - 1;
    }
    playAt(l.id, i);
  }

  // ---------- Adding media ----------
  function addFiles(files) {
    const list = activeList();
    let added = 0;
    for (const f of files) {
      if (!/^audio\//.test(f.type) && !/\.(mp3|wav)$/i.test(f.name)) continue;
      list.tracks.push({
        id: uid(), type: "local",
        title: f.name.replace(/\.[^.]+$/, ""),
        url: URL.createObjectURL(f),
      });
      added++;
    }
    if (added) render();
    else showMsg("Only MP3 and WAV files are supported.");
  }

  function addYouTube(url) {
    const m = url.match(/(?:youtube\.com\/(?:watch\?(?:.*&)?v=|embed\/|shorts\/|live\/)|youtu\.be\/)([\w-]{11})/);
    if (!m) { showMsg("That doesn't look like a YouTube link."); return false; }
    activeList().tracks.push({ id: uid(), type: "yt", title: `YouTube video · ${m[1]}`, ytId: m[1] });
    render();
    return true;
  }

  function showMsg(text) {
    $("#msg").textContent = text;
    clearTimeout(showMsg.t);
    showMsg.t = setTimeout(() => { $("#msg").textContent = ""; }, 3500);
  }

  // ---------- Removing and playlists ----------
  function removeTrack(i) {
    const l = activeList();
    const t = l.tracks[i];
    if (state.play.listId === l.id) {
      if (state.play.index === i) stopAll();
      else if (state.play.index > i) state.play.index--;
    }
    if (t.type === "local") URL.revokeObjectURL(t.url);
    l.tracks.splice(i, 1);
    render();
  }

  function newPlaylist() {
    const name = (window.prompt("Playlist name", `Playlist ${state.lists.length + 1}`) || "").trim();
    if (!name) return;
    const list = { id: uid(), name, tracks: [] };
    state.lists.push(list);
    state.activeId = list.id;
    render();
  }

  function deletePlaylist() {
    const l = activeList();
    if (state.lists.length < 2) return;
    if (!window.confirm(`Delete "${l.name}"?`)) return;
    if (state.play.listId === l.id) stopAll();
    l.tracks.forEach((t) => { if (t.type === "local") URL.revokeObjectURL(t.url); });
    state.lists = state.lists.filter((x) => x.id !== l.id);
    state.activeId = state.lists[0].id;
    render();
  }

  // ---------- Rendering ----------
  function render() {
    const sel = $("#listSelect");
    sel.innerHTML = state.lists
      .map((l) => `<o
