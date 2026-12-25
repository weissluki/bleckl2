# bleckl2 – GitHub Pages

Dieses Repository enthält ausschließlich den gebauten Stand der Angular-App. Der Quellcode bleibt separat in [weissluki/bleckla](https://github.com/weissluki/bleckla).

## GitHub Pages aktivieren

In den Repository-Einstellungen unter **Pages** als Quelle **Deploy from a branch**, Branch **main** und Ordner **/(root)** auswählen. Die Website ist anschließend unter <https://weissluki.github.io/bleckl2/> erreichbar.

## Website aktualisieren

Im Ordner `blecklangular` des Quellrepositories in PowerShell ausführen:

```powershell
npm run build -- --base-href /bleckl2/

$pages = '..\bleckl2'
$build = '.\dist\blecklangular\browser'
Get-ChildItem $pages -File | Where-Object { $_.Name -notin @('README.md', '.nojekyll') } | Remove-Item -Force
Copy-Item "$build\*" $pages -Recurse -Force
Copy-Item "$build\index.html" "$pages\404.html" -Force
git -C $pages add -A
git -C $pages commit -m "Update published site"
git -C $pages push
```

Quellcode und veröffentlichter Build lassen sich so unabhängig voneinander aktualisieren. Für ein Update zuerst den Quellcode im Repository `bleckla` ändern und pushen, danach den Build hierher übertragen und pushen.
