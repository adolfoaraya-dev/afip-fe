node --inspect app.js                                                                                           
   
test


#### GIT

Decodificar token hexadecimal: https://www.convertstring.com/es/EncodeDecode/HexEncode

configurar cred una sola vez:
```powershell
$hex="6769746875625F7061745F3131424F4D4C594749305076354433557653317235525F4F625258714979694C6C37566D7770366173573030473843573534344375576869577161347A69376B7277524554354744535A68516B5243667263"; 
$token=[Text.Encoding]::UTF8.GetString(($hex -split '(..)' | Where-Object {$_} | ForEach-Object {[Convert]::ToByte($_,16)}))

$auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("adolfoaraya-dev:$token"))
git config --local http.extraheader "AUTHORIZATION: basic $auth"
git config --local user.name "adolfoaraya-dev"
git config --local user.email "araya.info@gmail.com"
git remote set-url origin https://github.com/adolfoaraya-dev/afip-fe.git
```

Commits:
```powershell
git add .
git commit -m "doc"
git push -u origin main
```
