# Neviem: alpha builds

Finished test builds of the game **Neviem: The Prophets** (נביאים), an action adventure through the book of Genesis. The source of the game is not here.

**Play or download:** https://www.gavriel.site/en/neviem · **בעברית:** https://www.gavriel.site/neviem

Every build has a `NOTICES.txt` with the verse sources, the art credits and the licences. The game and its art are not free to copy, apart from the parts that `NOTICES.txt` names.

## iPhone

`.github/workflows/iphone.yml` takes the Xcode project from the latest release and builds it on a Mac at GitHub. Start it by hand under **Actions → iPhone → Run workflow**. With the four secrets below it uploads the app to TestFlight; without them it only checks that the app builds.

| Secret | Where it comes from |
| --- | --- |
| `APPLE_TEAM_ID` | developer.apple.com → Membership details |
| `ASC_ISSUER_ID` | App Store Connect → Users and Access → Integrations → App Store Connect API |
| `ASC_KEY_ID` | the same page, the key you create there (role: Admin) |
| `ASC_KEY_P8` | the whole text of the `.p8` file that Apple lets you download once |

The app must exist in App Store Connect with the bundle ID `site.gavriel.neviem`.
