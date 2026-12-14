# jiajia-web-games

A collection of small, self-contained web games and tools by **Zheng Jiajian**.
Every project is a single `index.html` — no build step, no dependencies to
install. Open the file in a browser, or try the live demos.

## Projects

| Project | What it is | Live demo |
| --- | --- | --- |
| [wheel](wheel/) | 抽奖大全 · 赌王 — a casino-style lottery arcade: prize wheel, scratch cards, slot machine, gacha, card draws and dice, with coins, levels, achievements and a draggable luck panel | https://jiajia82.com/wheel/ |
| [watermelon](watermelon/) | 合成大西瓜 — drop and merge fruits with physics until you grow a watermelon | https://jiajia82.com/watermelon/ |
| [sheep](sheep/) | 小羊叠叠乐 — layered tile-matching puzzle: collect three of a kind, don't fill the 7-slot tray | https://jiajia82.com/sheep/ |
| [node-test](node-test/) | NODE / PULSE — paste proxy node links (ss/vless/trojan…), parse them in the browser and check reachability honestly (no fabricated latency) | https://jiajia82.com/node-test/ |
| [drama](drama/) | 短剧脚本生成器 — generate short-drama scripts: characters, episode outlines, dialogue and shot prompts, exportable as text | https://jiajia82.com/drama/ |

## Run locally

```bash
git clone https://github.com/zhengjiajian83-eng/jiajia-web-games.git
cd jiajia-web-games
python3 -m http.server 8000
# open http://localhost:8000/wheel/ (or any other project folder)
```

Or simply double-click any project's `index.html`.

## Design notes

- Single-file HTML/CSS/JS per project, mobile-first, works offline after load.
- Progress is saved in `localStorage` (guarded with try/catch).
- Sound effects are synthesized with WebAudio — no audio assets.
- `node-test` runs fully client-side and never uploads the nodes you paste.

## License

MIT — see [LICENSE](LICENSE).
