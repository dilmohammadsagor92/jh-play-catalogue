# GitHub Repo diye Movie Update — Easy Guide (Banglish)

CloudStream-er moto system: app-e GitHub repo add korle, repo-r
`catalogue.json` theke movie Home-e chole ase, ar **repo theke movie
direct play hoy**. Notun movie add korte app update lagbe na — sudhu
GitHub-e JSON file-ta edit korlei hobe.

## Tomar setup (ready ache)

- **Public catalogue repo:** https://github.com/dilmohammadsagor92/jh-play-catalogue
  — app-e age thekei add kora ache. Keu app install korlei movie dekhte
  ar play korte parbe, GitHub login lagbe na.
- **App code repo private** ache (tomar code safe).

## Notun movie add korba kivabe

1. Phone/computer browser-e jao: https://github.com/dilmohammadsagor92/jh-play-catalogue
2. `catalogue.json` file-e click → pencil (edit) icon.
3. `items` list-e notun ekta block add koro:

```json
{
  "id": "amar-movie-1",
  "title": "Amar Movie",
  "posterUrl": "https://example.com/poster.jpg",
  "videoUrl": "https://example.com/movie.mp4",
  "category": "Movie",
  "year": 2026,
  "language": "Bangla",
  "premium": false,
  "featured": true,
  "synopsis": "Golpo ekhane likho"
}
```

4. **Commit changes** button-e tap koro. Bas!
5. App khulle auto refresh hobe; na hole Control Panel (Admin PIN) →
   GitHub Repo Source → **Refresh** dao. Movie Home-e asbe, tap korlei play.

## Field gulo

- `id` — unique naam (space chara, jemon `amar-movie-1`)
- `title` * — movie-r naam
- `videoUrl` * — direct MP4 othoba HLS (.m3u8) link. GitHub Releases-e
  video upload kore sei download link-o cholbe.
- `posterUrl` — image link; khali `""` rakhle sundor gradient poster hobe
- `category` — `Movie` / `Anime` / `Web Series` / `Live TV`
- `premium` — `true` hole Premium badge, `featured` — `true` hole boro banner-e

## Joruri kotha (public/private)

- **Public repo = sobai dekhte parbe.** Catalogue repo public rakha hoyeche
  jate je keu video dekhte pare — login lagbe na.
- **Private repo-r video normal user play korte parbe na** (GitHub login
  chaibe). Tai public user-er jonno catalogue + video link public hote hobe.
- Sudhu **nijer / licensed** content add koro. Pirated movie-r link dio na.
- JSON-e comma/bracket bhul hole app purano cache theke movie dekhabe,
  error Control Panel-e dekhabe — JSON thik kore abar commit koro.
- Onno repo add korte chaile: Control Panel → GitHub Repo Source →
  repo link paste → **Repo Add Koro**. Normal user repo add korte pare na,
  sudhu tumi admin PIN diye parba.
